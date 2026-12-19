# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-19

### Added

- Setup: `bootstrap.sh` installs the development, GPIO, I2C, audio and diagnostic packages, enables I2C, SPI and SSH,
  and adds the user to the hardware groups. `config.txt.example` has annotated boot configuration snippets.
- System tools: `pi-info.sh` health snapshot, `throttle-check.sh`, `stress-test.sh` with a CSV log, and
  `readonly-root.sh` to protect the SD card from power cuts.
- Power tools: `battery_monitor.py` (sysfs, MAX17048 or INA219), `low_battery_guard.py` for a clean shutdown,
  `battery_leds.py` for battery level on the button LEDs, and `power-save.sh`.
- GPIO tools: `buttons.py` maps buttons to commands with LED feedback and a `--test` mode, `gpio-scan.sh` scans
  pins, I2C and SPI, and `PINOUT.md` documents the 40-pin header.
- Display and audio tools: `backlight.sh`, `idle_dim.py`, `screen-test.py` and `speaker-test.sh`.
- Development workflow: `deploy.sh` and `deploy.ps1` with a watch mode, `find-pi.sh`, `setup-ssh-key.sh` and
  `backup-sd.sh`.
- systemd units for the battery guard, battery LEDs, idle dimming and buttons, with an install guide.
- A Python app template with gpiozero, logging, clean shutdown, a systemd unit and tests that run without hardware.
- CI with ShellCheck, Ruff and pytest (simulated GPIO) on Python 3.11 and 3.13.

[Unreleased]: https://github.com/JSP-IT/handlet-computer/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/JSP-IT/handlet-computer/releases/tag/v0.1.0
