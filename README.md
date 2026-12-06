# Sump Water Level Monitor

Monitors sump water levels using the JSN-SR04T ultrasonic sensor. Reports measurements in both centimeters and inches. Includes OLED display and web interface for real-time monitoring and calibration. Integrates with Home Assistant.

## Features

- JSN-SR04T ultrasonic distance sensing
- Readouts in cm and inches
- OTA updates + encrypted Home Assistant API
- Web interface with grouped sensor values
- Wi-Fi fallback hotspot for recovery

## Hardware

- ESP32-C3 (Seeed Studio XIAO)
- JSN-SR04T Waterproof Ultrasonic Sensor

## Wiring

| Sensor Pin | ESP32-C3 Pin |
|------------|--------------|
| VCC        | 5V           |
| GND        | GND          |
| TRIG       | GPIO1        |
| ECHO       | GPIO3        |

## Getting Started

1. Flash the ESP32-C3 using ESPHome.
2. Update `!secret` values in your secrets file.
3. Save folders under .esphome directory to your local HA esphome directory.
4. Power up and connect to the fallback AP if Wi-Fi fails.
5. Access the web interface at `http://<device-ip>`.

## Secrets

Add these to your ESPHome `secrets.yaml` (nothing sensitive lives in this repo):

```yaml
wifi_ssid: "YourSSID"
wifi_password: "YourWiFiPassword"
api_encryption_key: "base64 key from https://esphome.io/components/api/"   # also used for OTA
wifi_ap_password: "fallback-hotspot-password"
web_user: "admin"
web_pass: "web-ui-password"
password: "current-ota-password"               # first migration install only
```

**Moving an existing device to OTA encryption (ESPHome 2026.9+):** the first
install as shipped still answers the old firmware's OTA password. After it
succeeds, delete `allow_plaintext_upload` (and `password`, if present) from the
`ota:` block and install once more. Home Assistant will then ask for the new
API key.

## License

MIT License
