# Changelog

All notable changes to the Sump Monitor. The version matches `project: version` in the YAML.

## v1.1.0 — 2026-12-06

### Fixed
- The config compiles again: removed the `external_components` entry for a `components/` folder that doesn't exist, and the API key is no longer empty.
- The OLED showed the distance in metres labelled "in"; both pages now show inches.
- The display refreshes every second instead of every 50 ms.

### Removed
- Leftovers from the removed SEN0312 sensor (UART on GPIO0/2, byte buffer).
- Basin geometry settings and the capacity calculation. They were hidden, used the formula for a horizontal tank, and nothing used the result.
- Unused LED effects. The LED is on in green.

### Changed
- `neopixelbus` (deprecated) replaced with `esp32_rmt_led_strip`.
- File header filled in; README wiring matches the config (TRIG = GPIO3, ECHO = GPIO1).

### Security
- Secrets use the shared names (`api_encryption_key`, `wifi_ap_password`, `web_user`, `web_pass`); digest authentication; OTA encryption with the API key.

### Changed (shared layout for all jcamm3 ESPHome projects)
- `sump.yaml` moved from `.esphome/` to the repository root.
- Fonts come from Google Fonts at compile time (Arimo replaces Arial), so no font files are needed.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new.

## v1.0.0 — 2025-06-18

### Added
- Initial ESPHome configuration
- JSN-SR04T sensor with cm readout
- Template sensor for inches
- Web UI with sorting group
- OTA + API encryption support
- Wi-Fi fallback hotspot
