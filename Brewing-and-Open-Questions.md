# Brewing and Open Questions

## Two schools of moka brewing

Broadly, there are two opposite approaches:
- **James Hoffmann:** preheat the water.
- **Lance Hedrick:** start from cold water, no preheat.

In testing, neither is clearly better at the cup. But the no-preheat recipe has a measurement problem, described in a paper Lance shared:

> It has been already stressed out the absence of thermodynamic equilibrium between liquid and vapour phases of water, which results in a temperature difference sensed by probes whether immersed or not. Vapour conditions are driven by both evaporation from liquid-vapour separation surface and convective heat transfer with each surrounding surface.

From cold, the water in the boiler isn't uniform. It can be boiling next to the heater while the water around the sensor is still fairly cold, because still water doesn't carry heat well. A sensor close to the heater reads the pressure better but the real water temperature worse.

**The preheat recipe is more predictable.** The chamber is more stable, so the readings are more trustworthy.

**Idea:** a second sensor, plus a switch on the base to choose between "pure pressure" and "stable chamber" modes.

## Points of improvement

Help is very welcome on:
- **Code refactor.** C++ object management, UI libraries, PlatformIO and ESP32 best practices.
- **PID tuning.** The current integral scheduling (`Ki = 0.01 × delta`) is a simple linear model. There is probably something better.
- **More screens and boards.** SD-card configuration on the Waveshare board is still pending.
- **Sharing profiles.** Brews can be saved on the device (A/B/C) but not yet exported or shared.
- **Better boiling-point calibration.**
- **STL files, wiring diagrams, build guides.**

Share your recipes, profiles and brew curves in Discussions or Issues.
