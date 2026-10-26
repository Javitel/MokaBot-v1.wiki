# Usage

## First setup

1. Flash the firmware (see [[Building and Flashing]]).
2. Tap the **IP** button (top left). If no WiFi network is saved, the device opens a setup access point called **`ESP32 Wi-Fi Provisioning`**. Connect to it with your phone and pick your network. Tap IP again to cancel the portal.
3. Once connected, the IP button shows the device's address. Open **<http://mokabot.local>** (or the IP) in a browser.
4. **Calibrate the boiling point** before your first brew (see below).

## Modes

Swipe left or right on the main screen to switch between modes. Switching modes **turns the moka off**.

| Mode | What it does |
|---|---|
| **Extraction** | PID-controlled preheat → bloom → brew |
| **Manual power** | Heater on for a fixed 50–100% of the time, no PID. Switches off by itself at *boiling point + cut-off* |
| **Profiles** | Pick one of the saved brews (A, B, C) |

## Buttons

| Button | Tap | Long press |
|---|---|---|
| **OFF** | Switch off | Save the current target temperatures |
| **PREHEAT** | Start preheating | **Calibrate the boiling point** |
| **EXTRACT** | *Extraction:* start brewing (tap again to skip the bloom). *Manual power:* start | *Extraction:* brew with a manual bloom (up to 300 s, tap to end it). *Manual power:* save the percentage |
| **+ / −** | Target temperature, power %, or profile, depending on the mode | |
| **IP** | Connect / disconnect WiFi | Forget the saved WiFi network |
| **Colour** (pencil, top right) | Change the button colour (tap outside to cancel) | Check for a firmware update |
| **°C / °F** | Switch units | Show / hide decimals |

## Calibrating the boiling point

Pressure estimation depends on this, so do it at least once and again if you move to a different altitude.

1. Fill the boiler with water and heat it until it **boils steadily** (manual power is easiest).
2. **Long-press PREHEAT.** For 3 seconds the device records the **highest** temperature together with the current ambient pressure, and saves both.

You can also type the boiling temperature into the [[Settings Reference|settings page]].

## A typical brew

1. Fill the boiler, add the coffee and close the pot.
2. In **Extraction** mode, set the target with **+ / −** and tap **PREHEAT** (optional, depending on your recipe).
3. Tap **EXTRACT**. The pot heats to the bloom temperature, holds it for the bloom time, then goes to the brew target.
4. Follow the curve live at <http://mokabot.local>.
5. Tap **OFF** when done. While the moka is OFF you can save the brew to slot **A**, **B** or **C** from the web page.
