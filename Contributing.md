# Contributing

Thanks for wanting to improve MokaBot. The full guidelines are in [CONTRIBUTING.md](https://github.com/Javitel/MokaBot-v1/blob/main/CONTRIBUTING.md). In short:

- **Be constructive.** Explain the why, not just the what.
- **Test on real hardware.** Say which board you used and what you tested.
- **Don't weaken the safety checks** (see [[Safety]]) without discussing it first.
- **AI-assisted code is fine** if you have read, understood and tested it. No large automated refactors that nobody can explain.
- **One feature or fix per pull request.**
- **Build both boards** (`pio run`) before opening a PR. CI does the same.

## Reporting issues

Please include:
- your board and firmware version (shown in the OTA popup, or `custom_firmware_version`);
- what you expected and what happened;
- the serial log, especially around a reboot (`rst:` line, `Guru Meditation`, backtrace).

## A note on the license and patent

The author holds the patent on the MokaBot concept. The code and documents are released under **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)** (non-commercial, share-alike), so community contributions stay clear of intellectual-property disputes. By contributing, you agree to license your work under it. Questions about this are welcome, just get in touch.
