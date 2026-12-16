# Changelog

All notable changes to the Sump Monitor. The version matches `project: version` in the YAML.

## v1.6.3 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device.

## v1.6.2 — 2026-12-15

### Changed
- Wi-Fi never reboots the device when the network drops (`wifi: reboot_timeout: 0s`, now set for every device in esphome-common v2.11.0).
- The minimum ESPHome version comes from esphome-common v2.11.0 (2026.9.0); the device's old `min_version` is removed.
- Removed `show_test_card: false` from the display (it is the default).

## v1.6.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device starts at INFO, as before, and can be raised to DEBUG.

## v1.6.0 — 2026-12-12

### Changed
- Shorter entity names, so they fit on one line on the web page and in Home Assistant. Units move out of the names into the unit shown beside the value. Water Fill (%) → **Water Fill**; Water Height (in) → **Water Height**; Water Volume (gal) → **Water Volume**; Distance (raw) → **Distance**; Rise Rate (in per 5 min) → **Rise Rate** (unit in/5 min); High Water Alert (%) → **High Water Level**; Fast Rise Alert (in per 5 min) → **Fast Rise Limit** (unit in/5 min); Basin Radius (in) → **Basin Radius** (unit in); Basin Height (in) → **Basin Height** (unit in); Empty Distance (in) → **Empty Distance** (unit in); Full Distance (in) → **Full Distance** (unit in).

### Upgrading
- Each renamed entity appears in Home Assistant as a new entity. Give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it. A reading whose unit changed (Rise Rate, Fast Rise Limit) may raise a statistics notice in Home Assistant about the unit; accept the new unit there.

## v1.5.1 — 2026-12-12

### Changed
- Web page: High Water Alert (%), Fast Rise Alert (in per 5 min) moved from Alerts to **Settings**. The Alerts group now holds only the alerts themselves (on/off).

## v1.5.0 — 2026-12-12

### Added
- **Power Switch** (esphome-common `power.yaml`), first row of Controls. Off: High Water, Fast Rise and Sensor Fault stay clear, the OLED goes dark and the LED shows solid red; readings keep updating. On: the OLED comes back. Needs esphome-common v2.6.0 (`power.yaml`).

## v1.4.0 — 2026-12-12

### Added
- **High Water Alert** with its level setting (High Water Alert %, default 80 %), held 10 s so a splash does not trip it.
- **Fast Rise Alert** with **Rise Rate (in per 5 min)** and its setting (default 6 in per 5 min): an early warning of heavy inflow or a pump that is not keeping up.
- **Sensor Fault** (problem): on when the ultrasonic sensor has given no reading for 60 s.
- New **Alerts** group on the web page. The status LED shows green = ok, blinking red = High Water or Fast Rise, blinking yellow = Sensor Fault (it is left alone while turned off).

### Fixed
- Basin Radius, Basin Height, Empty Distance and Full Distance are now kept across a reboot (they went back to their defaults).

## v1.3.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). No device groups. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.

## v1.2.7 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Onboard LED is in the shared **Device** group (it had no group, so it showed in a second Settings card). The empty Status group is removed and Settings moved to the standard place, just before Device and System.

## v1.2.6 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Sump water level monitor`.

## v1.2.5 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.2.4 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:pump`, which picks the device drawing.

## v1.2.3 — 2026-12-08

### Changed
- OTA migration finished: updates are encrypted with the device's API key; the temporary `password` / `allow_plaintext_upload` lines and their secret are removed.
- Browser upload enabled (`ota: platform: web_server`), protected by the web login.

## v1.2.2 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `sump_monitor__encryption_key` and `sump_monitor__ota_password`.

## v1.2.1 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `sump_monitor_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.
- The OTA password secret is renamed `sump_monitor_ota_password` (was `sump_ota_password`), so every secret starts with the device name.

## v1.2.0 — 2026-12-08

Rebuilt from v1.1.0 (2026-03-03), the config running on its Home Assistant. The v1.1.0 published on 2026-12-06 was built from an older file and is superseded.

### Changed
- OLED refresh every 1 s instead of 50 ms.

### Changed (shared layout for all jcamm3 ESPHome projects)
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)); the device keeps only its own sorting groups.
- API key, OTA, fallback-hotspot and web-login values come from `secrets.yaml` (see `secrets.example.yaml`); nothing secret is in the file.
- OTA updates are encrypted with the API key (ESPHome 2026.9+); see README for the two-step switch.
- Standard file header, section names, emoji web UI groups and fallback-hotspot name; the in-file change history moved to this file.

