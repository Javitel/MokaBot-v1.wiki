# Hardware

## Bill of materials

| Part | Notes |
|---|---|
| **Controller**: WT32-SC01 **or** Waveshare ESP32-S3-Touch-LCD-3.5B | ⚠️ The **WT32-SC01 Plus is not supported**. The Waveshare board adds a speaker for button beeps |
| **ADS1115** 16-bit ADC | Reads the thermistor. Don't buy the cheapest one |
| **NTC 50k 3950, M6 thread** | Temperature probe in the boiler. [Example](https://es.aliexpress.com/item/1005006189248088.html) |
| **2 kΩ resistor, 1% or better** | Fixed half of the thermistor divider. Precision matters: any error here becomes a temperature error |
| **BMP280** | Ambient pressure and temperature. A BME280 also works (same registers) |
| **5 V 2 A power supply** | [Example](https://es.aliexpress.com/item/1005004434305525.html) |
| **Relay / SSR** for the heater | Switched by the heater pin (active HIGH). Rate it for the heater's mains current |
| **C13 female connector** | Mains inlet. [Example](https://es.aliexpress.com/item/1005009947629857.html) |
| **Round switch** | [Example](https://es.aliexpress.com/item/1005013351974257.html) |
| **Kettle connector** | Base-to-pot connection. [Example](https://es.aliexpress.com/item/1005012049626600.html) |
| **Electric moka pot** | See below |

## Notes on sensors

> [!WARNING]
> **BMP280 modules are often unreliable.** Close to a dozen had to be thrown away during development. Budget **€5–10 per sensor** for the ADS1115 and the BMP280 and buy from a seller you trust. Cheap clones can cost you hours wondering why the pressure won't read or is off.

- Get **5 V-compatible** modules. With 3.3 V-only modules the wiring may need to change.
- At startup the firmware looks for the BMP280 at `0x76` and `0x77` and accepts chip IDs `0x58`, `0x56`, `0x57` (clones) and `0x60` (BME280). If it doesn't find one, it scans the I2C bus and prints what it finds on the serial monitor (see [[Troubleshooting]]).

## Moka pot

The current reference pot is the **De'Longhi Alicia** (electric):
- It has screw mounting points.
- The heater is strong for the volume.
- The heater is built into the aluminium base, like a kettle.
- It has a hardware thermostat that cuts the heater at about 140 °C. MokaBot's software limit (135 °C) sits below it.

Other moka pots should work, but the experience may be less smooth. Ideas, STLs and support for other pots are welcome. Open an issue or a discussion.

## Enclosure

*TODO: STL files for the WT32-SC01 and Waveshare 3.5B bases.*
