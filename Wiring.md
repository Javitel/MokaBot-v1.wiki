# Wiring

> [!IMPORTANT]
> Official wiring diagrams are still a **TODO**. The tables below come from the firmware (`src/devices/boardPins.hpp`, `src/logic/moka.cpp`). Check them against your own build, and please contribute a diagram if you make one.

> [!CAUTION]
> The heater runs on **mains voltage**. If you are not qualified to work with mains wiring, get help from someone who is. Use a properly rated relay or SSR, fuse it, and earth the metal parts.

## Controller pins

| Signal | WT32-SC01 | Waveshare S3 3.5B |
|---|---|---|
| Heater relay (active **HIGH**) | GPIO **32** | GPIO **17** ⚠️ placeholder |
| I2C SDA (sensors) | GPIO **21** | GPIO **8** (shared with the on-board I2C bus) |
| I2C SCL (sensors) | GPIO **22** | GPIO **7** (shared with the on-board I2C bus) |

**Waveshare:** `PIN_HEATER = 17` is a placeholder and the build prints a warning about it. GPIO17 is the camera VSYNC line, which is free when no camera is attached. Set it in `src/devices/boardPins.hpp` to the GPIO your relay is wired to.

## I2C devices

All sensors share one I2C bus (200 ms timeout per transaction).

| Device | Address | Notes |
|---|---|---|
| ADS1115 | `0x48` | ADDR pin to GND |
| BMP280 | `0x76` (SDO → GND) or `0x77` (SDO → VCC) | The firmware tries both |

## Thermistor divider (ADS1115)

The ADC runs at ±6.144 V full scale, so a 5 V divider is fine.

```
 Vref ──┬───────────────► ADS1115 A3   (reference / supply voltage)
        │
      [NTC 50k 3950]
        │
        ├───────────────► ADS1115 A0   (divider midpoint)
        │
      [2 kΩ 1%]
        │
 GND ───┴───────────────► ADS1115 GND
```

The firmware computes `R_ntc = (V_A3 − V_A0) · R_fixed / V_A0`. If you change the fixed resistor, enter its real value in the settings page (`Fixed resistor`).

If A0 reads 0 V or the full reference voltage, the probe is treated as **disconnected or shorted** and the heater is switched off.
