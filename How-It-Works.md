# How It Works

MokaBot combines two appliances you already know:

1. **A moka pot.** This is the "cuore" of the brewer and it brews exactly like a moka pot always has. Water in the bottom chamber heats up, steam pressure builds, and that pressure pushes the water up through the coffee bed.
2. **A temperature-controlled kettle.** A sensor reads the temperature and a PID controller switches a heater on and off to hold a target temperature.

What links them is physics: in a closed boiler, **pressure and temperature are tied together**. If you control the temperature, you control the pressure.

## From temperature to pressure

Water boils at a known temperature for a given pressure. The **Clausius-Clapeyron equation** tells you how that boiling point moves when the pressure changes. If you know one point on the curve (the boiling point at today's atmospheric pressure), you can work out the pressure for any other temperature.

MokaBot does this:

1. **Calibration.** It measures the boiling point of the water at the current ambient pressure. The BMP280 sensor gives the ambient pressure (see [[Usage#calibrating-the-boiling-point]]).
2. **Estimation.** Once the water is above that boiling point, the internal pressure is estimated as:

```
P = P_cal · exp( (L / R) · (1 / T_cal − 1 / T) )

P_cal  ambient pressure at calibration (bar)
T_cal  calibrated boiling point (K)
T      current water temperature (K)
L      latent heat of vaporisation of water = 40 700 J/mol
R      gas constant = 8.3145 J/(mol·K)
```

Below the boiling point the pot is not pressurised, so the firmware reports the ambient pressure instead.

It also goes the other way. The firmware works out the boiling point at the *current* ambient pressure, so the bloom and the manual-power cut-off follow the weather and the altitude:

```
1 / T_boil = 1 / T_cal − (R / L) · ln(P_now / P_cal)
```

The code is in `src/logic/pressureSensor.cpp` (`getPressureByTemp`, `getBoilingTemp`).

## The third leg: the coffee

Temperature and pressure are two legs of the stool. The **resistance of the coffee bed** (grind size and dose) is the third. A lower brew pressure gives a slower flow, so you grind coarser to get the same flow rate back, and the other way round. That is why James Hoffmann ground coarser in [his MokaBot video](https://youtu.be/UGf7mtfhOFM?t=669).

## Brew phases (Extraction mode)

| Phase | Status code | Target | What happens |
|---|---|---|---|
| OFF | 0 | – | Heater always off |
| Preheat | 1 | Heating target (max 110 °C) | Gets the water up to temperature |
| Bloom | 2 | Calibrated boiling point + *bloom offset* | Enough pressure to wet the coffee bed but not enough to push water through the spout. Lasts *bloom time* seconds (or until you skip it) |
| Brew | 2 | Boiling/brew target (max 125 °C) | Full extraction |
| Manual power | 3 | – | No PID. Fixed duty cycle until boiling point + cut-off |

The bloom timer starts once the water reaches the bloom temperature. The page also records a brew history at one sample per second, up to 15 minutes.

## The PID controller

- The heater is driven with **time-proportional control** in a 250 ms window: the PID output sets how long the relay stays on in each window.
- Far from the target (±12 °C) the controller runs in **bang-bang** mode (full on / full off). Close to the target, PID takes over.
- Default gains: `P = 40.2`, `I = 0.01`, `D = 0.085`.
- **Integral scheduling.** Heat loss grows with the difference between the target and the room. So the I setting is a factor *per degree*, and the real integral gain is `Ki = I × (target − ambient temperature)`. With a delta of about 70 °C that gives Ki ≈ 0.7, which was measured to be stable. Ki is recomputed on every target change. The ambient temperature comes from the BMP280.

This is a simple model and PID tuning is one of the open [[Brewing and Open Questions|points of improvement]].

## Temperature measurement

- An **NTC 50k 3950** thermistor in a voltage divider with a **2 kΩ precision resistor**, read by an **ADS1115** 16-bit ADC.
- The ADC also reads the divider's supply voltage, so changes in the supply don't skew the result.
- Resistance is turned into temperature with the **Steinhart-Hart** equation. The coefficients can be changed in the [[Settings Reference]].
- Readings are averaged, outliers are retried, and small changes (< 2 °C) are smoothed 75/25 against the previous value.
- Five failed reads in a row, or an open or shorted divider, mark the sensor as **disconnected (−127)**. This switches the heater off (see [[Safety]]).

## Firmware architecture

The firmware uses FreeRTOS tasks on both cores. Everything on the shared I2C bus (touch, ADS1115, BMP280) runs on core 0, and the UI (LVGL) runs on core 1. That way rendering never delays sensor traffic.

| Task | Core | Period | Job |
|---|---|---|---|
| `sensors` | 0 | 150 ms | Reads the NTC through the ADS1115 |
| `ambientData` | 0 | 2 s | Reads ambient pressure and temperature (BMP280) |
| `webserver` | 0 | – | HTTP server, WiFi, mDNS |
| `ota` | 0 | on demand | Firmware download |
| `process` | 1 | 250 ms | Safety checks, PID / manual power, state machine |
| `brewTimer` | 1 | 100 ms | Bloom and brew timers while extracting |
| `history` | 1 | 1 s | Records the brew curve |
| `UI`, `labels` | 1 | – | LVGL screen |

| Path | Contents |
|---|---|
| `src/logic/moka.cpp` | Control loop, PID, NTC reading, safety |
| `src/logic/pressureSensor.cpp` | BMP280, calibration, Clausius-Clapeyron |
| `src/logic/brewHistory.cpp` | Brew recording and saved slots A/B/C |
| `src/logic/webserver.cpp` | Web pages, JSON API, WiFi provisioning |
| `src/logic/ota.cpp` | Over-the-air updates |
| `src/devices/` | Display/touch drivers and pins for each board |
| `src/ui/` | LVGL screens and button events |
| `data/` | Web pages (compiled into the firmware) |
