# MokaBot Wiki

**MokaBot** turns a classic moka pot into a temperature- and pressure-controlled coffee brewer. It combines the moka pot itself with the idea behind a smart kettle: a temperature sensor, a heater driven by a PID controller and some physics. From the water temperature, MokaBot estimates the pressure inside the pot and holds it where you want it.

The firmware runs on an ESP32 touch-screen board. You get an on-screen UI, a web page that plots your brew live, saved brew profiles and over-the-air firmware updates.

> [!NOTE]
> MokaBot is a community project under the **CC BY-NC-SA 4.0** (non-commercial) license. See [[Contributing]] for how to help.

## Start here

| If you want to… | Read |
|---|---|
| Understand the idea and the physics | [[How It Works]] |
| Buy the parts | [[Hardware]] |
| Wire the electronics | [[Wiring]] |
| Build and flash the firmware | [[Building and Flashing]] |
| Set up WiFi and learn the buttons | [[Usage]] |
| Use the brew chart and settings pages | [[Web Interface]] |
| Tune PID, thermistor, bloom… | [[Settings Reference]] |
| Update the firmware without a cable | [[Firmware Updates (OTA)]] |
| Know what protects the pot and you | [[Safety]] |
| Fix something that isn't working | [[Troubleshooting]] |
| Talk about recipes and open problems | [[Brewing and Open Questions]] |

## Supported boards

| Board | Environment | Notes |
|---|---|---|
| WT32-SC01 (**not** the Plus) | `WT32-SC01-MOKA` | Original target |
| Waveshare ESP32-S3-Touch-LCD-3.5B | `WAVESHARE-S3-TOUCH-LCD-3_5B-MOKA` | Has a speaker for button beeps. The heater pin is a placeholder (see [[Wiring]]) |

## Project status

Working on real hardware and used daily. Still missing:
- STL files for the screen enclosures
- Wiring diagrams for both boards (the pin tables in [[Wiring]] are taken from the firmware)
- Step-by-step build instructions (moka pot, WT32-SC01 base, Waveshare 3.5B base)

If you want to help, these are a good place to start.

## Links

- Source code: <https://github.com/Javitel/MokaBot-v1>
- Inspiration: [James Hoffmann's video on MokaBot](https://youtu.be/UGf7mtfhOFM?t=669)
- Support the project: [Buy Me a Coffee](https://buymeacoffee.com/javitel)
