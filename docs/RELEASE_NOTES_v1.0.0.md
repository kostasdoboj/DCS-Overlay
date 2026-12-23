**DCS Overlay v1.0.0, the first public release.**

A live, read-only overlay for DCS World. It shows any DCS-BIOS cockpit value, plus timers, text lines, a bullseye readout and hotkey marks, in a click-through window on top of the game.

### Download

**DCS Overlay.exe** is below. It's one file and needs no installation and no Python. Put it in a folder of its own, since it saves its settings next to itself.

You need [DCS-BIOS (Skunkworks)](https://github.com/DCS-Skunkworks/dcs-bios/releases) installed, and DCS in borderless or windowed mode.

### Highlights

- Values from any aircraft DCS-BIOS supports, detected automatically, with a separate overlay for each aircraft.
- Min/max scaling to real units, warnings with flashing and a beep, show-only-when rules and trend arrows.
- Several overlay groups, each with its own position and style.
- Stopwatch, countdown, text lines, bullseye and marks, with keyboard or joystick hotkeys that never block DCS.

The full feature list and setup guide are in the README on the repository's front page, and in CHANGELOG.md.

### Antivirus and SmartScreen warnings

New, unsigned apps built with PyInstaller are sometimes flagged by mistake. Check your download against this hash:

```
SHA-256: PASTE_THE_HASH_HERE
```

To check it yourself: `certutil -hashfile "DCS Overlay.exe" SHA256`

### Known limits

- No VR support yet, because the overlay is a desktop window.
- Coordinates are latitude/longitude only, with no MGRS.
- Only joystick buttons 1–32 work, not hat switches.
- Bullseye and marks need the server to allow position export.
