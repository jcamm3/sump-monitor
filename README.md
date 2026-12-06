# Sump Monitor

Measures the distance from the top of a sump pit to the water with a JSN-SR04T waterproof ultrasonic sensor on an ESP32-C3 running ESPHome, and shows it on an OLED, the web UI and in Home Assistant.

**Version 1.1.0** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

## Features

- JSN-SR04T waterproof ultrasonic sensor (about 20–600 cm), reported in metres and inches
- SSD1306 OLED with the clock and distance
- Web interface (ESPHome web server v3) and encrypted Home Assistant API and OTA

## Hardware

| Component | Details |
|---|---|
| Microcontroller | ESP32-C3-DevKitM-1 |
| Distance sensor | JSN-SR04T waterproof ultrasonic sensor, 5 V |
| Display | SSD1306 128×64 OLED (I²C `0x3C`) |
| Status LED | Onboard WS2811-type RGB LED |

## Wiring

| Signal | GPIO | Notes |
|---|---|---|
| JSN-SR04T TRIG | GPIO3 | Inverted |
| JSN-SR04T ECHO | GPIO1 | |
| I²C SDA | GPIO7 | OLED |
| I²C SCL | GPIO9 | OLED |
| RGB LED | GPIO8 | Onboard |

> Power the sensor from 5 V. Mount it facing straight down at the water surface.

## Getting Started

1. Copy `sump.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant). Fonts are downloaded from Google Fonts when it compiles, so nothing else is needed.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to your `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Sump Fallback Hotspot**.

**Moving an existing device to OTA encryption.** Updates are encrypted with the API key. A device still running older firmware needs one install as shipped (`allow_plaintext_upload: true`, plus its current OTA password). After it succeeds, delete `allow_plaintext_upload` and `password` from the `ota:` block and install again. Home Assistant asks for the new API key after the first install.

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
