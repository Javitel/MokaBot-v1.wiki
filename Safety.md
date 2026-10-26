# Safety

MokaBot heats a pressurised vessel with a mains heater. The firmware has several layers of protection, but **it does not replace the moka pot's safety valve or the heater's hardware thermostat**. Never disable either of them.

## Built-in protections

| Protection | Behaviour |
|---|---|
| **Over-temperature limit** | Above **135 °C** the heater is switched off and the moka goes OFF, in every mode. This is below the base's hardware thermostat (~140 °C) |
| **Sensor disconnected** | 5 failed reads in a row, or an open or shorted thermistor, give a reading of −127. The heater is switched off. Manual power stops for good and does not restart when the reading comes back |
| **Manual power cut-off** | Manual power switches off at boiling point (at the current ambient pressure) + cut-off, limited to ±10 °C |
| **Manual power needs a sensor** | Manual power won't start without a valid temperature |
| **Target limits** | Preheat ≤ 110 °C, brew ≤ 125 °C |
| **Firmware updates** | The moka is switched off before any OTA download or `.bin` upload |
| **Mode change** | Swiping to another mode switches the moka off |

## Your responsibility

- Wire mains properly: a rated relay or SSR, a fuse, earth, insulation.
- Never run the pot dry.
- Don't leave it unattended while it is heating.
- The web interface has no password, so keep it on a trusted network.

> [!IMPORTANT]
> Contributions must **not** weaken these safety checks without discussing it first (see [[Contributing]]).
