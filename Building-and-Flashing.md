# Building and Flashing

The firmware is built with [PlatformIO](https://platformio.org/) (VS Code extension or CLI).

## Build

```bash
git clone https://github.com/Javitel/MokaBot-v1.git
cd MokaBot-v1
pio run                                   # builds every board
pio run -e WT32-SC01-MOKA                 # just the WT32-SC01
pio run -e WAVESHARE-S3-TOUCH-LCD-3_5B-MOKA   # just the Waveshare
```

- The web pages in `data/` are **embedded in the firmware**. There is no filesystem image to upload, and OTA updates carry the pages along with the code.
- After each build, `ota-images.py` copies the firmware to `build/<board>.bin` and writes `build/<board>.version`. These are the files used for [[Firmware Updates (OTA)]].
- The version is set by `custom_firmware_version` in `platformio.ini`. Bump it for every release.
- GitHub Actions (`.github/workflows/build.yml`) builds both boards on every push and pull request.

## Flash over USB

```bash
pio run -e WT32-SC01-MOKA -t upload
# or
pio run -e WAVESHARE-S3-TOUCH-LCD-3_5B-MOKA -t upload
```

Serial monitor (115200 baud, with the ESP32 exception decoder):

```bash
pio device monitor
```

## Main dependencies

Installed automatically by PlatformIO:
- LVGL 8.4.0 (UI)
- LovyanGFX (WT32-SC01 display), Arduino_GFX ≥ 1.6 (Waveshare display)
- AutoPID, Adafruit BMP280, ADS1X15 (robtillaart), WiFiProvisioner
- Platform: pioarduino `platform-espressif32` 53.03.11 (Arduino-ESP32 core 3.x) for both boards

> [!TIP]
> Both environments use the **same** platform release on purpose. Mixing releases made them overwrite each other's toolchain (`xtensa-esp32-elf-objcopy: command not found`).
