# Troubleshooting

Open the serial monitor (`pio device monitor`, 115200 baud) first. Most problems show up there.

## Temperature shows −127 / heater won't turn on

The thermistor reading is invalid.
- Check the NTC and the 2 kΩ divider, and the ADS1115 wiring (A0 = midpoint, A3 = reference). See [[Wiring]].
- Check that the ADS1115 answers at `0x48`.
- A loose connector on the kettle base is a common cause.

## Pressure is wrong or missing

- On boot, look for `Pressure sensor found at 0x76/0x77…`.
- `BMP280 not found at 0x76/0x77` means the firmware disabled pressure and ambient temperature. It then prints an **I2C scan**:
  - `I2C devices found: none` or a different address: check the wiring and the SDO pin.
  - `Device at 0x.. has unsupported chip ID 0x..`: a clone the firmware doesn't recognise. Please report the ID.
  - `I2C bus: N probe timeouts`: SDA or SCL is held low, pull-ups are missing, or there is a wiring problem.
- BMP280 modules fail often. Try another one (see [[Hardware]]).
- Recalibrate the boiling point (see [[Usage#calibrating-the-boiling-point]]).

## Temperature is off by a few degrees

- Enter the **measured** value of the fixed resistor in settings.
- Calibrate the Steinhart-Hart coefficients for your probe (see [[Settings Reference]]).

## Can't reach http://mokabot.local

- Some Android devices and Windows setups don't support mDNS. Use the IP shown on the IP button.
- Make sure your phone or computer is on the same network.

## WiFi setup portal doesn't appear

Long-press **IP** to forget the saved network, then tap IP again.

## OTA says "unknown" or doesn't update

- The URL must point to the **folder**, and the folder must contain both `<board>.bin` and `<board>.version`.
- Test the URL in a browser: `<folder>/wt32-sc01.version` should show the version number.

## Board reboots

Copy the serial log around the reboot, especially the `rst:` line and any `Guru Meditation` / backtrace. The exception decoder is enabled in `platformio.ini`. Open an issue with it (see [[Contributing]]).

## Build error `xtensa-esp32-elf-objcopy: command not found`

Both environments have to use the same platform release. Don't change one without the other. Delete `.pio/` and build again.
