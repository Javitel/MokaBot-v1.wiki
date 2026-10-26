# Firmware Updates (OTA)

You can update MokaBot without a USB cable in two ways.

## 1. From a URL (recommended)

1. Host a folder over HTTP or HTTPS (a web server, a NAS, a GitHub Pages site…).
2. Put the files that `pio run` leaves in `build/` into that folder:
   - `wt32-sc01.bin` + `wt32-sc01.version`, and/or
   - `waveshare-s3-touch-lcd-3.5b.bin` + `waveshare-s3-touch-lcd-3.5b.version`
3. On `/settings`, set **Firmware folder URL** to that folder (for example `https://example.com/mokabot/`).
4. On the device, **long-press the colour (pencil) button**.

The device reads `<folder>/<board>.version` and compares it with its own version:
- **Newer version:** asks you to confirm (waits 60 s).
- **Same version:** offers a reinstall.
- **Version file can't be read:** nothing is downloaded.

During the update the moka is switched **off**, progress is shown on screen, and the board reboots when it's done. You can cancel at any stage and the running firmware is kept.

## 2. Upload a .bin

On `/settings`, pick the `.bin` for your board and upload it. The moka switches off, the image is written to the inactive OTA partition, and the board reboots into it.

> [!TIP]
> Make sure you upload the image for **your** board. The WT32-SC01 and the Waveshare board need different binaries.
