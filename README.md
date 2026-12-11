# Prometheus Temperature Exporter

This is designed to work in conjunction with the Pico Temperature Monitor.

That multicasts the temperatures onto the network so that anything that wishes to
consume temperatures can just subscribe to the multicast group.

This daemon receives those multicast packets and updates sensors such that Prometheus
can scrape them.

You know the rest of the drill. You can then draw graphs in Graphana, alert if the cat
basket is too cold, etc.

## Features

- **Automatic addition of new sensors**: New sensors are automatically detected and added
- **Temperature, humidity and CO2**: each is exported for the locations that send it (e.g. humidity from an SHT30, CO2 from an SCD41)
- **Locations**: several sensors can report for one location (e.g. an SHT30 and an SCD41 both named `Kitchen`)
- **Health metrics**: spot a location that stops sending, and a sensor that stops giving good values
- **Sensor recovery events**: count each time a unit's sensor got stuck and what the unit did to fix it, so you can alert on it
- **Per-location ranges**: discard implausible values (e.g. a DS18B20's 85.0 power-on value) with a range per sensor
- **Robust**: a malformed packet is logged and skipped rather than stopping the daemon
- **Grafana dashboards**: an environment overview of all locations, with linked detail dashboards for temperature, humidity and CO2 in [`grafana/`](grafana/) (see [Dashboards](#dashboards))

## Installation

**Note:** You may want to check that your network supports multicast, doesn't block it (intentionally or otherwise).

1. Copy `prometheus_temperatured` to `/usr/local/bin/`
1. Copy `prometheus_temperatured.service` to `/etc/systemd/system/`
1. Copy `prometheus_temperatured.defaults` to `/etc/default/prometheus_temperatured`
1. Copy `prometheus_temperatured.ranges` to `/etc/prometheus_temperatured.ranges`, edit it to suit your sensors, and add `-r /etc/prometheus_temperatured.ranges` to `TEMPERATURED_OPTIONS` in `/etc/default/prometheus_temperatured` (optional, but recommended; see [Measurement Ranges](#measurement-ranges))
1. Enable the service: `sudo systemctl enable prometheus_temperatured.service`
1. Start the service: `sudo systemctl start prometheus_temperatured.service`

Your probes should be automatically picked up.

6. Configure Prometheus

   ...add the following snippet to your `prometheus.yml` configuration.

   ```
   - job_name: 'temperature'
     static_configs:
       - targets: ['192.0.2.100:8000']
   ```

7. Check the config `sudo promtool check config /path/to/prometheus.yml`
8. HUP Prometheus to pick up the config change `killall -HUP prometheus`

## Configuration

You will want to check that the default config options work for your setup.

The default here match with the defaults in the code running on the pico if you stuck to them.

### Options

- **-s \<integer>**: The TCP port that the HTTP server will listen on for connections from prometheus for the purposes of scraping the temperature metrics. Defaults to `8000`.
- **-i \<string>**: The IP address that the multicast listener should bind to. Defaults to `0.0.0.0`.
- **-g \<string>**: The multicast group that the multicast packets are being sent to. Defaults to `239.0.0.1`.
- **-p \<integer>**: The UDP port that the multicast packets are expected to arrive on. Defaults to `11235`.
- **-r \<file>**: A per-location measurement ranges file. Defaults to none, using the built-in ranges.

### Measurement Ranges

Each measurement is checked before it's used. A value that isn't a number (including `null`), or is
outside its range, is discarded, logged, and counted in `sensor_measurement_rejected_total`. The other
measurements in the same packet are still used.

Ranges come from the file given with `-r` (see the template `prometheus_temperatured.ranges`):

```ini
[DEFAULT]
temperature = -10:45
humidity = 0:100
co2 = 300:10000

[BoilerFlow]
temperature = -10:110
```

- `measurement = min:max`, inclusive.
- `[DEFAULT]` applies to every location.
- A section named after a location (its `sensor_name`, i.e. the name with spaces removed) overrides only the measurements it lists. It applies to every sensor reporting for that location.
- Anything not set in the file uses the built-in range: temperature `-55:125` (the DS18B20's spec), humidity `0:100`, co2 `0:40000` (the SCD4x's output range).
- The file is read at startup; restart the daemon after changing it. A mistake in the file stops the daemon from starting, with a message saying what's wrong.

The built-in temperature range is deliberately wide, so on its own it won't catch the DS18B20's error
values (`85.0` at power-on, `-127` when disconnected). A sane `[DEFAULT]` for rooms, with overrides for
the heating system, loft, outside etc., will.

## Metrics

| Metric | Labels | Meaning |
|---|---|---|
| `temperature` | `friendly_name`, `sensor_name` | Temperature in Celsius |
| `humidity` | `friendly_name`, `sensor_name` | Relative humidity in %; only for locations that send it |
| `co2` | `friendly_name`, `sensor_name` | CO2 concentration in ppm; only for locations that send it |
| `sensor_last_seen_timestamp` | `friendly_name`, `sensor_name` | When we last received a valid packet for the location, whatever its measurements were. With several sensors at one location, this only shows that at least one of them is still sending. |
| `sensor_measurement_last_seen_timestamp` | `friendly_name`, `sensor_name`, `measurement` | When we last accepted that measurement for the location. Each measurement at a location comes from one sensor, so this is what catches a single dead sensor in a shared location. |
| `sensor_measurement_rejected_total` | `sensor_name`, `measurement`, `reason` | Count of discarded measurements; `reason` is `invalid` or `out_of_range` |
| `sensor_info` | `sensor_name`, `sensor_id`, `model`, `fw`, `version` | Always `1`; one series per sensor at each location, with the sensor's details as labels. `sensor_id` is the packet's `sensor` field. Fields an older probe doesn't send are empty. When they change, that sensor's old label set is removed. |
| `sensor_events_total` | `sensor_name`, `sensor_id`, `event`, `action` | How many [event packets](#event-packets) arrived: a sensor stopped giving data, and the probe's attempts to fix it. Use it for graphs and history. |
| `sensor_event_last_timestamp` | `sensor_name`, `sensor_id`, `event`, `action` | When that event last arrived. **Use this one for alerts** (see [Alerts](#alerts)). |

The `sensor_name` label carries the **location** (the label name is kept so existing graphs carry on working).

The firmware version is deliberately a label on `sensor_info` and not on the measurement metrics, so a
firmware update doesn't start a new series for every graph.

**Upgrading from 2.x:** `sensor_info` has a new `sensor_id` label, so its series change. A query that
joins on `sensor_info` by `sensor_name` alone may now match several series for one location; add
`sensor_id` to the join, or aggregate first. The new `co2` metric needs no changes elsewhere.

**Upgrading from 1.x:** `temperature_last_seen_timestamp` is replaced by `sensor_last_seen_timestamp`
and `sensor_measurement_last_seen_timestamp`, and 1.1.0's `sensor_version` label is gone. Update queries
before upgrading; see [Queries](#queries).

## Packets

Each unit multicasts one JSON packet per reading, one per sensor, e.g. a newer unit with an SHT30:

```json
{"type": "reading", "model": "sht30", "name": "MainBedroom", "sensor": "1a2b3c4d", "temperature": 20.92, "humidity": 49.9, "offset": 0.0, "fw": "1.24.1", "version": "1.1.0"}
```

an SCD41 at the same location, which by default sends only CO2:

```json
{"type": "reading", "model": "scd41", "name": "MainBedroom", "sensor": "1cab65073b57", "co2": 466, "fw": "1.24.1", "version": "3.0.0"}
```

and an older probe with a DS18B20:

```json
{"type": "temperature", "name": "ColdWaterTank", "sensor": "28ff...", "temperature": 4.5, "offset": 0.0, "version": "1.0"}
```

| Field | Required | Meaning |
|---|---|---|
| `type` | yes | `"reading"`, or `"temperature"` from older probes (still accepted). `"event"` packets are counted separately (see [Event packets](#event-packets)). Packets of any other type are ignored. |
| `name` | yes | The location, becomes `sensor_name` (spaces removed) and `friendly_name` |
| `temperature` | no | Celsius |
| `humidity` | no | Relative humidity, % |
| `co2` | no | CO2, ppm |
| `sensor` | no | The sensor's ID (DS18B20 ROM code or chip serial), exported as `sensor_id` on `sensor_info` |
| `model` | no | Sensor chip, e.g. `ds18b20`, `sht30`, `scd41` |
| `fw` | no | MicroPython release on the probe |
| `version` | no | Probe code version |
| `offset`, `rh_offset` | no | Informational, not exported |

No measurement is present in every packet: from firmware 3.0.0, `temperature` is only there if that sensor publishes it. A packet should carry at least one measurement. If a sensor read fails, the probe should leave the field
out or send `null`, never a made-up value. Either way, that measurement's
`sensor_measurement_last_seen_timestamp` stops advancing, which is what the alerts below look for.

**Deploy the daemon (2.0.0 or later) before any probe that sends `"type": "reading"`**: 1.x ignores those packets.

### Event packets

From firmware 3.3.0, a unit also sends `"type": "event"` packets when a sensor stops giving data and the unit tries to fix it. Today only the SCD4x CO2 sensor sends them. For example:

```json
{"type": "event", "event": "attempt", "action": "reinit", "attempt": 3, "ok": true, "model": "scd41", "name": "MainBedroom", "sensor": "1cab65073b57", "status": "0x0000", "since_data_s": 52, "uptime_s": 3601, "fw": "1.29.0", "version": "3.3.0"}
```

`event` is one of:

| `event` | Means |
|---|---|
| `stall` | The sensor has given no new data for about 15 s |
| `attempt` | The unit tried to fix it, using `action` |
| `failed` | About 15 s after that attempt, still no data |
| `recovered` | Data is back; `action` is the last attempt made, so the one that worked |

`action` is what the attempt did. The unit tries them in this order:

| `action` | What it does |
|---|---|
| `restart` | Stops and starts the sensor (tried twice) |
| `reinit` | Makes the sensor reload its saved settings |
| `power_down` | Switches the sensor's insides off and on (SCD41/SCD43 only) |

How the daemon handles them:

- Each event is counted in `sensor_events_total` and timestamped in `sensor_event_last_timestamp`, labelled by location, sensor, event and action. A `stall` has no action, so it's labelled `action="none"`.
- An event name or action the daemon doesn't know is logged and ignored. That keeps the number of series small.
- An event isn't a reading. It doesn't update `sensor_last_seen_timestamp` or any measurement.
- The other fields are for people reading the daemon's log; they aren't exported.

Older daemons ignore event packets, so units and the daemon can be upgraded in either order.

### Glossary

- **unit**: one Pico (or other board) running the firmware. A unit can have several sensors attached.
- **sensor**: one physical sensor chip or probe attached to a unit (a DS18B20, SHT30, SCD41...). It's identified in packets by `sensor` (the DS18B20 ROM code or the chip serial) and `model`.
- **location**: what a reading is *about*, set by `name` (e.g. `Kitchen`, `BoilerFlow`). Several sensors can report for the same location.
- **measurement**: one quantity: `temperature`, `humidity`, `co2`.
- **reading**: one packet. One sensor's published measurements for its location at one moment.

The `sensor_name` label carries the **location**, not the sensor (the label name is kept so existing graphs carry on working). The `measurement` label holds the measurement's name.

## Grafana

I'm kinda new to this, for sure, so I'm very much open to you correcting me or making
suggestions.

### Friendly Names

Each sensor has a sensor name in the config on the pico, which gets chucked in the multicast packet.

So, for example. I have one called ColdWaterTank.

To make these names more friendly for Grafana output, I split them on each capital letter and output them with spaces, so the above becomes "Cold Water Tank".

### Queries

Aggregate by `friendly_name, sensor_name` so that series from older versions (1.1.0 had a
`sensor_version` label) join up into one line per sensor:

```
avg_over_time(max by (friendly_name, sensor_name) (temperature{friendly_name=~"$friendly_name"})[1m:])
```

The same works for `humidity` and `co2`.

### Dew Point and Absolute Humidity

The daemon only exports the raw `temperature` and `humidity`. `prometheus_temperatured.rules.yml`
contains Prometheus recording rules that derive, for every probe reporting both:

- `sensor:dewpoint`: dew point in Celsius (Magnus formula)
- `sensor:absolute_humidity`: grams of water per cubic metre

Installation instructions are at the top of the file. They only produce values from when they're loaded.

### Dashboards

[`grafana/`](grafana/) has dashboards that you can import as they are, and change to suit:

| File | Title (uid) | Shows | Needs |
|------|-------------|-------|-------|
| [`grafana/environment.json`](grafana/environment.json) | Environment (`temperatured-environment`) | The overview, for every location:<br>• Counts of what needs attention: silent locations, stale measurements, rejected readings in the last hour, locations below 3 °C, locations within 3 °C of their dew point, and CO2 above 1000 ppm.<br>• A table with each location's latest temperature, humidity, margin above dew point, CO2 and last-seen time.<br>• Small temperature, humidity and CO2 trend graphs. | Exporter 2.0.0+. The dew point columns need the [recording rules](#dew-point-and-absolute-humidity); CO2 needs exporter 3.0.0+ |
| [`grafana/temperature.json`](grafana/temperature.json) | Temperature (`temperatured-temperature`) | Temperature now (blue below 3 °C, frost risk), a graph with min/mean/max/last in the legend, rate of change in °C per hour, seconds since the last temperature reading, and rejected readings | Exporter 2.0.0+ |
| [`grafana/humidity.json`](grafana/humidity.json) | Humidity (`temperatured-humidity`) | Relative humidity, absolute humidity, dew point, and margin above dew point (condensation risk) | Exporter 2.0.0+. Everything except relative humidity also needs the [recording rules](#dew-point-and-absolute-humidity) |
| [`grafana/co2.json`](grafana/co2.json) | CO2 (`temperatured-co2`) | CO2 now, peak and time above 1000 ppm over the time range, a graph with 800/1000/1400 ppm bands, and seconds since the last CO2 reading | Exporter 3.0.0+, and pico-temperature 3.0.0+ with an SCD4x |

To import one:
1. In Grafana, go to **Dashboards → New → Import**.
1. Upload the JSON file.
1. When asked, pick the Prometheus data source that scrapes this exporter.

Each dashboard has a **Location** picker at the top, which allows several choices and has an "All" option, so you can look at a subset. The fixed uid means importing it again updates the dashboard rather than duplicating it.

Start with **Environment**. Picking a location there narrows everything on it to that location. Import all four dashboards, because the links between them find each other by uid and tag. They carry the location and time range with them:

- In the Locations table:
  - Click a location to narrow the overview to it.
  - Click a temperature, humidity, dew point or CO2 value to open that measurement's dashboard for that location.
- The attention tiles and trend graphs link to the matching detail dashboard, from the link icon in the panel header.
- The **Detail** links at the top go to the detail dashboards, which are tagged `temperature`. Each detail dashboard has an **Overview** link back to the dashboard tagged `environment`.

The temperature dashboard is deliberately generic. On my own dashboards I also have graphs of fixed groups of locations, for example the sensors on my heating system. To make one, copy the Temperature panel and replace `$friendly_name` in its query with a fixed regex such as `Flow|Return|Hot Water Tank`.

### Alerts

I have a basic alert set up to notify me if the temperature of the water in the cold tank in the loft goes below 3 celcius.

Some suggested health alerts:

- A location has stopped sending:
  `time() - max by (sensor_name) (max_over_time(sensor_last_seen_timestamp[1d])) > 60`
- A sensor has stopped giving good values (use this one for locations with several sensors, where the alert above only fires once all of them stop):
  `time() - max by (sensor_name, measurement) (max_over_time(sensor_measurement_last_seen_timestamp[1d])) > 60`
- A sensor is flaky:
  `sum by (sensor_name, measurement) (increase(sensor_measurement_rejected_total[15m])) > 0`

The `max_over_time(...[1d])` keeps the first two alerting if the daemon restarts while something is
already broken (the daemon won't recreate a series it hasn't heard from since it started).

Alerts for a sensor that stopped giving data (needs firmware 3.3.0 or later). Each fires for 15 minutes after the event, then clears by itself:

- A deeper fix was tried (`reinit` or `power_down`), whether it worked or not:
  `time() - sensor_event_last_timestamp{event="attempt", action=~"reinit|power_down"} < 900`
- It worked:
  `time() - sensor_event_last_timestamp{event="recovered", action=~"reinit|power_down"} < 900`
- It didn't work:
  `time() - sensor_event_last_timestamp{event="failed", action=~"reinit|power_down"} < 900`

To hear about every stall, including those a simple restart fixes, use `event="stall"` instead.

These use the timestamp, not `increase(sensor_events_total[...])`. The first event from a sensor creates a new counter series that starts at 1. `increase()` sees no rise, so it would miss the first event, which is the one you most want to hear about.

Each alert's labels say which location (`sensor_name`), which `event` and which `action`, so you can put them in the notification text.

## TODO

See [TODO.md](TODO.md).

## Copyright

Copyright (c) 2025 Karl Dyson

## License

Licensed under the Apache License, Version 2.0. See the LICENSE file for details.

## Warranty

There's no warranty either implicit or implied that suggests this code is fit for purpose.

I am not responsible if you use this code without checking its suitability for your use
case and wake up one morning to find your cat is too cold, or too warm.
