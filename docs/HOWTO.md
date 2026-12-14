# Sump Monitor: how to use it

Watches the water in a sump basin with a waterproof ultrasonic sensor mounted above it, and warns when the water gets high or rises fast.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **Sump Fallback Hotspot**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | **Water Fill** (%) as a ring, plus Water Height, Water Volume and Rise Rate |
| **Alerts** | High Water Alert, Fast Rise Alert, Sensor Fault |
| **Controls** | Power Switch |
| **Settings** | Basin size, the empty and full distances, and the alert limits |
| **Device** | Onboard LED, Restart, Safe Mode |
| **Diagnostics** | the raw **Distance** from the sensor (in metres), plus the usual Status, Uptime, WiFi Signal and so on |

**Water Height** is how deep the water is (Empty Distance minus the measured distance). **Water Fill** is that height as a percentage of the basin height, **Water Volume** is gallons in the basin, and **Rise Rate** is how many inches it rose in the last 5 minutes (negative while the pump empties it).

**Status LED:** green = all fine, blinking red = High Water or Fast Rise, blinking yellow = Sensor Fault, solid red = Power Switch off.

**OLED:** clock, distance and water height, then the water height in large digits.

## Setting it up for your basin

1. With the basin dry (or at the level you want to call empty), read **Distance** in Diagnostics and convert to inches; set **Empty Distance** to that.
2. Set **Full Distance** to the sensor-to-water distance at the level you want to call full.
3. Set **Basin Radius** and **Basin Height** in inches so the volume is right.

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

Off: the alerts and Sensor Fault stay clear, the OLED goes dark and the LED shows solid red. Use it while you work on the pump. On: the OLED comes back and the alerts are live again.

## Alerts

| Alert | Turns on when | What to do |
|---|---|---|
| **High Water Alert** | Water Fill reaches **High Water Level** (default 80 %) for 10 s. It clears 5 % below that. | Check the sump pump is running and its float isn't stuck. |
| **Fast Rise Alert** | The water rose more than **Fast Rise Limit** (default 6 in) in 5 minutes | Heavy inflow, or the pump isn't keeping up. An early warning before High Water. |
| **Sensor Fault** | No distance reading for 60 s | The readings are stale; see Troubleshooting. |

## Settings

| Setting | Default | Range |
|---|---|---|
| Basin Radius | 12 in | 10–30 in |
| Basin Height | 36 in | 12–48 in |
| Empty Distance | 36 in | 12–60 in |
| Full Distance | 5 in | 1–20 in |
| High Water Level | 80 % | 10–100 % |
| Fast Rise Limit | 6 in per 5 min | 1–24 in |

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: INFO after every restart. Raise it to DEBUG while you chase a problem; it goes back to INFO at the next restart. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Sensor Fault** is on | The ultrasonic sensor has stopped answering: unplugged, broken wire, or water or condensation on its face. Wipe the face and check the plug. |
| Readings jump around | Splashing, foam or a pipe in the beam. Aim the sensor at clear water away from the inflow. The firmware already smooths over five readings. |
| Water Height is negative or Water Fill is above 100 % | **Empty Distance** or **Full Distance** doesn't match the basin. Set them again as above. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
