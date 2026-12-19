The first release of the developer tools for [Handlet](https://handlet.eu), the battery-powered Raspberry Pi 4B handheld computer with a 5" screen, speaker, LED buttons and a 40-pin GPIO extension.

## What's included

- **Setup:** `bootstrap.sh` installs packages, enables I2C, SPI and SSH, and sets up the hardware groups. `config.txt.example` has annotated boot configuration snippets.
- **System:** health snapshot, throttling decoder, CPU stress test with a CSV log, and a read-only root filesystem switch that protects the SD card from power cuts.
- **Power:** battery monitoring (sysfs, MAX17048 or INA219), a low-battery guard that shuts down cleanly, battery level on the button LEDs, and a power-save mode.
- **GPIO:** button-to-command mapping with LED feedback and a test mode, a pin, I2C and SPI scanner, and a 40-pin header reference.
- **Display and audio:** backlight control, idle dimming, screen and touch test patterns, and a speaker test.
- **Development workflow:** deploy over SSH from Linux, macOS or Windows (with a watch mode), Pi discovery on the LAN, SSH key setup and SD card backup over the network.
- **Services and template:** systemd units for the background tools, and a Python app template with tests that run without hardware.

## Downloads

`handlet-computer-0.1.0.tar.gz` and `handlet-computer-0.1.0.zip` contain the same files as the repository at this tag. Check them against `SHA256SUMS`, for example with `sha256sum --check SHA256SUMS`.

## Requirements

Raspberry Pi 4B with Raspberry Pi OS Bookworm or newer, and Python 3.9 or newer. Tested in CI on Python 3.11 and 3.13 with simulated GPIO.

Licensed under the MIT License.
