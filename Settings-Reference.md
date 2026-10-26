# Settings Reference

All settings are on the **`/settings`** page and are stored in the ESP32's flash (NVS), so they survive reboots and firmware updates. Under the hood the page calls `/set?<Param>=<value>`.

| Setting | `/set` param | Default | Meaning |
|---|---|---|---|
| P | `PVal` | 40.2 | Proportional gain |
| I | `IVal` | 0.01 | Integral gain **per degree** of (target − ambient). Real Ki = I × delta (see [[How It Works#the-pid-controller]]) |
| D | `DVal` | 0.085 | Derivative gain |
| Fixed resistor | `RVal` | 2000 Ω | The divider's fixed resistor. Enter its measured value for best accuracy |
| Steinhart-Hart A | `SHA` | 0.9032071364e-3 | Thermistor coefficient |
| Steinhart-Hart B | `SHB` | 2.086434938e-4 | Thermistor coefficient |
| Steinhart-Hart C | `SHC` | 1.597510723e-7 | Thermistor coefficient |
| Bloom time | `BloomTime` | 0 s (no bloom) | How long the bloom phase lasts |
| Bloom offset | `BloomOffset` | 0 °C | Bloom target = calibrated boiling point + offset (min −20) |
| Boiling temperature | `BoilTemp` | 100 °C | Sets the calibrated boiling point by hand (uses the current ambient pressure) |
| Manual power cut-off | `ManualCutoff` | +3 °C | Manual power stops at boiling point + this value (−10 … +10) |
| Button colour | `ButtonColor` | – | `#rrggbb` |
| Fahrenheit | `Fahrenheit` | 0 | `1` shows °F |
| Decimals | `Decimals` | – | `1` shows decimals |
| Firmware folder URL | `OtaUrl` | empty | See [[Firmware Updates (OTA)]] |

Targets set on the device:
- **Preheat target**: up to 110 °C (default 92 °C)
- **Brew target**: up to 125 °C (default 106 °C)

Long-press **OFF** to save them.

## Thermistor coefficients

The defaults are for an NTC 50k 3950. If you use another probe, or want better accuracy, measure its resistance at three known temperatures (for example ice water, room temperature and boiling water) and calculate A, B and C with a Steinhart-Hart calculator.
