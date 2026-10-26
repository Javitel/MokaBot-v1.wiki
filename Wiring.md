# Wiring

The connections below have been checked against a real build.

> [!CAUTION]
> The heater runs on **mains voltage**. If you are not qualified to work with mains wiring, get help from someone who is. Use a properly rated relay or SSR, fuse it, and earth the metal parts.

## Diagrams

### WT32-SC01

[![WT32-SC01 wiring](images/wt32-sc01-wiring.png)](images/wt32-sc01-wiring.png)

### Waveshare ESP32-S3-Touch-LCD-3.5B

[![Waveshare ESP32-S3-Touch-LCD-3.5B wiring](images/waveshare-s3-3.5b-wiring.png)](images/waveshare-s3-3.5b-wiring.png)

Click an image to open it at full size.

## Controller pins

| Signal | WT32-SC01 | Waveshare S3 3.5B |
|---|---|---|
| Heater relay (active **HIGH**) | GPIO **32** (header 29) | GPIO **17** (header 16) |
| I2C SDA (sensors) | GPIO **18** (header 17, I2C_SDA, shared with touch) | GPIO **8** (header 28, shared with the on-board I2C bus) |
| I2C SCL (sensors) | GPIO **19** (header 15, I2C_SCL, shared with touch) | GPIO **7** (header 26, shared with the on-board I2C bus) |
| 5 V | header 1 | header 2 |
| GND | header 5 | header 4 |

Header numbers follow each manufacturer's pinout. On the Waveshare board, pin 1 is BAT (the Li-ion cell): never feed 5 V into it.

**Waveshare:** the heater uses GPIO17, which is the camera VSYNC line. It is free as long as no camera is attached, and it has been tested on real hardware.

## I2C devices

The sensors share one I2C bus with the touch controller (200 ms timeout per transaction).

| Device | Address | Notes |
|---|---|---|
| ADS1115 | `0x48` | ADDR pin to GND |
| BMP280 | `0x76` (SDO → GND) or `0x77` (SDO → VCC) | The firmware tries both |
| Touch controller | `0x38` (WT32-SC01, FT6336) / `0x3B` (Waveshare) | On the board; already on the bus |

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
