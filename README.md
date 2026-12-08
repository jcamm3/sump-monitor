# Sump Monitor

Monitors a sump basin on an ESP32-C3 with a JSN-SR04T waterproof ultrasonic sensor: water height, fill percentage and volume, shown on an OLED, the web UI and in Home Assistant.

**Version 1.2.2** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

## Features

- JSN-SR04T distance with a median filter and out-of-range guard
- Water height, fill %, and volume in gallons (upright cylinder)
- Basin geometry and empty/full calibration settable from the web UI
- SSD1306 OLED with clock, distance, height and fill %
- RGB status LED driven by water level

## Hardware

Ultrasonic Distance:
  - JSN-SR04T, UART-mode wiring on GPIO1/GPIO3
  - Median filter (window 5) for splash/humidity stability
  - Timeout guard to suppress out-of-range readings
Water Metrics (derived):
  - Water height (in): empty_distance - measured_distance
  - Fill % : water_height / max_water_height * 100
  - Volume (gal): π × r² × water_height / 231
Display:
  - SSD1306 128x64 OLED over I2C (0x3C)
  - Page 1: Clock + raw distance + water height
  - Page 2: Water height large readout
Status LED:
  - WS2811 NeoPixel on GPIO8
  - Green on boot; color driven by water level thresholds
Connectivity:
  - WiFi with fallback AP
  - ESPHome native API (HA integration)
  - Built-in web server (v3) with sorted groups

## Wiring

| GPIO | Connects to |
|---|---|
| GPIO1 | JSN-SR04T Echo (input) |
| GPIO3 | JSN-SR04T Trigger (output, inverted) |
| GPIO7 | I2C SDA (OLED) |
| GPIO8 | WS2811 NeoPixel data |
| GPIO9 | I2C SCL (OLED) |

## Getting Started

1. Copy `sump-monitor.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant).
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (login `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Sump Fallback Hotspot**.
5. Set the basin size and the empty/full distances (see Usage Notes).

**Moving an existing device to OTA encryption.** Updates are encrypted with the device's API key. A device still running older firmware needs one install as shipped (`allow_plaintext_upload: true`, plus its current OTA password). After it succeeds, delete `allow_plaintext_upload` and `password` from the `ota:` block and install again. If `sump_monitor__encryption_key` holds a new key (not the one the device runs now), Home Assistant asks for it after the first install.

## Usage Notes

- Set empty_distance_in to the sensor-to-basin-floor distance
    (measured when basin is dry).
  - Set full_distance_in to the sensor-to-water distance at the
    desired "full" alarm threshold.
  - Basin radius and height can be tuned via Config section of
    web UI; volume is recalculated every minute automatically.
  - Water height = empty_distance_in - measured distance.
    Positive value means water is present.

CHANGELOG: see CHANGELOG.md

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
