# RAK Energy Card

A standalone Home Assistant Lovelace custom card for monitoring a three-phase electrical system.

This card is independently registered as `rak-energy-card` and does not register or overwrite the original Engineer Ismail card elements.

## Features

- Phase A, B and C power, voltage and current sensors
- Total live power calculated from the available phase power sensors
- Individual phase readings in the card details
- Optional total energy sensor
- Separate single-sensor RAK Power Card
- Editable watt thresholds and individual range colours for the Power Card
- RAK Radar Card for LD2410-style mmWave presence sensors
- RAK Air Quality Card with AQI dial and colour-coded readings
- Visual configuration editors
- HACS-compatible repository layout

## Installation

### HACS (custom repository)

1. Add this GitHub repository to HACS as an integration of type **Dashboard**.
2. Install **RAK Cards**.
3. Add the resource if HACS does not add it automatically:
   - URL: `/hacsfiles/rak-cards/rak-energy-card.js`
   - Resource type: `JavaScript Module`
4. Add the card to a dashboard using the YAML below.

## Card configuration

```yaml
type: custom:rak-energy-card
name: 3 Phase Energy
icon: mdi:lightning-bolt

power: sensor.spm02_wifi_power_a
voltage: sensor.spm02_wifi_phase_a_voltage
current: sensor.spm02_wifi_phase_a_current

power_b: sensor.spm02_wifi_power_b
voltage_b: sensor.spm02_wifi_phase_b_voltage
current_b: sensor.spm02_wifi_phase_b_current

power_c: sensor.spm02_wifi_power_c
voltage_c: sensor.spm02_wifi_phase_c_voltage
current_c: sensor.spm02_wifi_phase_c_current

energy: sensor.spm02_wifi_energy
max_power: 15000
```

### Sensor options

| Option | Description |
|---|---|
| `power`, `voltage`, `current` | Phase A power, voltage and current |
| `power_b`, `voltage_b`, `current_b` | Phase B power, voltage and current |
| `power_c`, `voltage_c`, `current_c` | Phase C power, voltage and current |
| `energy` | Optional total energy sensor |
| `max_power` | Total power in watts represented by a full dial (default: 15000 W) |

The total live power dial sums the configured phase power readings. The energy value is read from the single `energy` entity; it is not calculated by the card.

## Power Card (single- or three-phase)

Use `custom:rak-power-card` for a compact power monitor. You can configure one, two or three phase power sensors. When multiple phases are selected, the dial and threshold colour use the sum of all configured phase readings, and the card shows each phase separately.

```yaml
type: custom:rak-power-card
name: Total Power
icon: mdi:flash
power: sensor.spm02_wifi_power_a
power_b: sensor.spm02_wifi_power_b
power_c: sensor.spm02_wifi_power_c

low_threshold: 50
high_threshold: 200
max_power: 15000

low_color: [22, 163, 74]
medium_color: [22, 163, 74]
high_color: [220, 38, 38]
```

The defaults are green below 50 W, green from 50 W through 200 W, and red above 200 W. Both thresholds and each range colour can be edited in the visual editor or YAML. Threshold comparisons are made in watts; sensors reported in kW are converted to watts. `max_power` controls the dial scale only. Existing single-sensor configurations using `power` continue to work.

| Option | Description | Default |
|---|---|---|
| `power` | Phase A power sensor (required for Phase A) | — |
| `power_b` | Phase B power sensor (optional) | — |
| `power_c` | Phase C power sensor (optional) | — |
| `low_threshold` | Upper limit of the first range, in watts | `50` |
| `high_threshold` | Upper limit of the middle range, in watts | `200` |
| `low_color` | Colour below the low threshold | Green |
| `medium_color` | Colour between the thresholds, inclusive | Green |
| `high_color` | Colour above the high threshold | Red |
| `max_power` | Power represented by a full dial, in watts | `1000` |

The total is shown only when all configured phase sensors have valid readings, to avoid displaying an understated total when a phase is unavailable. Individual phase readings remain visible so you can identify a sensor that is offline. Colours can be supplied as RGB arrays (for example `[22, 163, 74]`) or CSS hex colours (for example `"#16a34a"`).

## RAK Lights Card

Use `custom:rak-lights-card` for a lights and switches grid like the room card layout. The **Card title** field is editable in the visual editor, so you can name it `Living Room Lights`, `Outdoor Lights`, or anything else. Use the entity selector to choose the lights and switches shown in the tiles. The header includes an All On / All Off control.

```yaml
type: custom:rak-lights-card
name: Living Room Lights
icon: mdi:lightbulb-group
entities:
  - light.living_room_main
  - switch.living_room_warm_light
  - switch.car_porch_light
```

You can also assign custom labels and icons to individual tiles in YAML:

```yaml
type: custom:rak-lights-card
name: Ground Floor Lights
icon: mdi:lightbulb-group
entities:
  - entity: light.living_room_main
    name: Living Room Main Light
    icon: mdi:ceiling-light
  - entity: switch.car_porch_light
    name: Car Porch Light
    icon: mdi:coach-lamp
```

The visual editor lets you change the card title and select the light/switch entities. Custom per-tile labels and icons can be set in YAML as shown above.

## RAK Lights Card: brightness and colour controls

The standalone `custom:rak-lights-card` supports `light` and `switch` entities. Light tiles include a small adjustment icon. Select it to reveal the controls supported by that light:

- Brightness slider for dimmable lights
- Colour-temperature (CCT) slider for tunable-white lights, using Kelvin
- RGB colour picker for RGB/HS/XY-capable colour lights
- Switch entities remain on/off only

Home Assistant receives `light.turn_on` calls with `brightness_pct`, `color_temp_kelvin`, or `rgb_color` as appropriate. Controls are shown according to each light entity's `supported_color_modes` and reported attributes. Home Assistant may convert RGB to the native colour mode supported by the light.

```yaml
type: custom:rak-lights-card
name: Lights living room
icon: mdi:lamps
entities:
  - entity: light.living_room_rgb
    name: RGB Light
  - entity: light.living_room_cct
    name: CCT Light
  - entity: switch.car_porch_light
    name: Car Porch Light
```

## RAK Radar Card

Use `custom:rak-radar-card` for LD2410-style mmWave presence sensors (ESPHome `ld2410`). The header shows Occupied / Clear / Offline, a half-circle range view draws the moving target (red) and still target (blue) as arcs at their distance, with brightness following the target energy, and the dashed arc marks the detection distance. The rows show each target's distance and energy, with an energy bar behind the row.

The LD2410 reports distance only, not direction, so the arcs show how far away a target is, not where it is.

```yaml
type: custom:rak-radar-card
name: Bedroom
icon: mdi:radar
presence: binary_sensor.esphome_web_574e4d_presence
moving_target: binary_sensor.esphome_web_574e4d_moving_target
still_target: binary_sensor.esphome_web_574e4d_still_target
moving_distance: sensor.esphome_web_574e4d_moving_distance
still_distance: sensor.esphome_web_574e4d_still_distance
move_energy: sensor.esphome_web_574e4d_move_energy
still_energy: sensor.esphome_web_574e4d_still_energy
detection_distance: sensor.esphome_web_574e4d_detection_distance
max_distance: 600

on_color: [22, 163, 74]
moving_color: [220, 38, 38]
still_color: [37, 99, 235]
detection_color: [245, 158, 11]
```

| Option | Description | Default |
|---|---|---|
| `presence` | Presence binary sensor (required) | — |
| `moving_target`, `still_target` | Target binary sensors. If omitted, a non-zero distance counts as a detected target | — |
| `moving_distance`, `still_distance` | Target distance sensors (cm, m or mm; converted automatically) | — |
| `move_energy`, `still_energy` | Target energy sensors (%) | — |
| `detection_distance` | Detection distance sensor (optional) | — |
| `max_distance` | Range shown by the outer ring, in cm. Match your max gate (gates × 75 cm) | `600` |
| `show_sweep` | Animate the sweep line while occupied | `true` |
| `on_color` | Occupied colour (header icon, badge, sweep) | Green |
| `moving_color`, `still_color`, `detection_color` | Target and detection arc colours | Red, blue, amber |

The card also accepts the shared `style` option (`midnight`, `gold`, `amber`, `theme`) and the other look options in the visual editor. When added from the card picker, it fills in the other sensors from the same ESPHome device as the first presence sensor it finds.

## RAK Air Quality Card

Use `custom:rak-air-card` for an air quality monitor such as the APC1 (AQI 1–5). The dial shows the AQI and takes the colour of its level (Good, Fair, Moderate, Poor, Hazardous). Temperature, humidity and eCO2 sit beside the dial; TVOC and particulate readings appear as tiles below. Each reading has a coloured dot for its level, and WiFi signal and uptime are shown in the footer. Tap any reading to open its history.

```yaml
type: custom:rak-air-card
name: Air Quality
icon: mdi:air-filter
aqi: sensor.apc1_air_monitor_apc1_aqi
temperature: sensor.apc1_air_monitor_apc1_temperature
humidity: sensor.apc1_air_monitor_apc1_humidity
eco2: sensor.apc1_air_monitor_apc1_eco2
tvoc: sensor.apc1_air_monitor_apc1_tvoc
pm2_5: sensor.apc1_air_monitor_apc1_pm2_5
pm10: sensor.apc1_air_monitor_apc1_pm10
pm1_0: sensor.apc1_air_monitor_apc1_pm1_0
rssi: sensor.apc1_air_monitor_apc1_rssi
uptime: sensor.apc1_air_monitor_apc1_uptime
```

Every sensor is optional; the card shows only what is configured. Level colours (`good_color`, `fair_color`, `moderate_color`, `poor_color`, `hazardous_color`, `cool_color`) accept RGB arrays or hex colours, and `style` selects the look.

| Reading | Good | Fair | Moderate | Poor |
|---|---|---|---|---|
| AQI | 1 | 2 | 3 | 4 (5 = Hazardous) |
| eCO2 (ppm) | < 600 | < 1000 | < 1500 | ≥ 1500 |
| TVOC (ppb) | < 220 | < 660 | < 2200 | ≥ 2200 |
| PM2.5 and PM1.0 (µg/m³) | < 12 | < 35 | < 55 | ≥ 55 |
| PM10 (µg/m³) | < 54 | < 154 | < 254 | ≥ 254 |

Temperature is cool below 20 °C, good below 26 °C, moderate below 30 °C and poor above. Humidity is moderate below 30 %, good below 60 % and cool (humid) above. When added from the card picker, the card fills in the other sensors from the same device as the first `_aqi` sensor it finds.

## Attribution and license

This project is derived from **Engineer Ismail Cards**. The original MIT license and copyright notice are retained in `LICENSE`. The three-phase energy-card changes and independent RAK card packaging are modifications.