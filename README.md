<p align="center">
  A live, read-only on-screen overlay for <b>DCS World</b>.<br>
  Shows any value <a href="https://github.com/DCS-Skunkworks/dcs-bios">DCS-BIOS</a> exports from your cockpit, plus timers, notes, a bullseye readout and marks.<br>
  It's drawn on top of the game in a click-through window and never touches the game.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest release</b></a>
</p>

<p align="center">
<img width="344" height="371" alt="image" src="https://github.com/user-attachments/assets/225da1ed-9e89-4622-81c5-d6a10128baba" />
</p>

<p align="center">
  <a href="https://modhangar.com/mods/dcs-overlay/"><img src="https://modhangar.com/insignia/modhangar-en.png" alt="DCS Overlay on Modhangar" /></a>
</p>


## Why

- **It doesn't get in the way.** It only reads data. It never sends anything to DCS, never blocks a key or button, and lets your clicks pass through to the game.
- **It fits any aircraft DCS-BIOS supports.** It detects your aircraft when you get in the cockpit and keeps a separate overlay for each one.
- **It's one exe.** Download it and run it. You don't need to install Python or anything else.

## Features

**DCS-BIOS values**
- Search every value DCS-BIOS exports for your aircraft, filter by category, and watch live numbers as you browse.
- Rename values, and set a min and max to turn raw 0–65535 numbers into real units, plus a unit and decimals.
- Show on/off values as your own text, for example `DOWN` / `UP`.

**Tools** (they work in every aircraft)
- **Stopwatch and countdown timers:** start, stop and reset them with hotkeys. A countdown warns at 00:00, which suits a time on target or a fuel-check reminder.
- **Text lines:** frequencies, TACAN channels, callsigns or the package plan.
- **Bullseye:** your position from bulls, bearing/range, the way you report it on the radio.
- **Marks:** press a hotkey to save where you are. The overlay then shows the bearing and range back to that spot.

**Warnings and rules**
- Warn below or above a limit, flash the value as a solid bar, and beep once when it enters the warning range.
- **Show only when:** for example, show gear only when it's down, or fuel only when it's below 2000.
- **Trend arrows** ▲▼ for climbing or descending values.

**Layout and style**
- **Groups:** separate blocks you place anywhere on screen, for example engine data bottom left and nav top right.
- Per group: text size, opacity, text color, warning color, column or single-row layout, and no background or a dark panel.
- Hotkeys for timers, marks and show/hide work from the keyboard (combos like Ctrl+Shift+M) or joystick buttons.

## Screenshots

| Overlay tab | Warnings and rules |
|---|---|
| ![Overlay tab](docs/screenshots/overlay-tab.png) | ![Warnings and rules](docs/screenshots/warnings-and-rules.png) |
| **Marks** | **Appearance** |
| ![Marks](docs/screenshots/tools-marks.png) | ![Appearance](docs/screenshots/appearance.png) |

## Requirements

- Windows 10 or 11
- [DCS-BIOS (Skunkworks)](https://github.com/DCS-Skunkworks/dcs-bios/releases), installed into `Saved Games\DCS\Scripts`
- DCS set to **borderless** or **windowed**. Exclusive fullscreen can hide the overlay.

## Getting started

1. Download **`DCS Overlay.exe`** from the [latest release](../../releases/latest).
2. Put it in a folder of its own, for example `Desktop\DCS Overlay\`. It saves its settings next to itself.
3. Double-click it, start a mission and get in the cockpit. The top of the window shows **Live:** and your aircraft's name.
4. Under **DCS-BIOS values**, search for something like `altitude` and double-click it to add it.
5. Click **Move overlay**, drag the overlay where you want it, then click **Lock overlay**.
6. Minimize the window and fly.

**Try it without DCS:** right-click the exe and choose **Create shortcut**. Then open the shortcut's **Properties** and add ` --demo` after the closing quote in **Target**. The demo shows moving values, timers, a bullseye and a mark.

**Windows SmartScreen or your antivirus may warn you about the exe.** That's common for new, unsigned apps built with PyInstaller. You can check the download against the SHA-256 hash in the release notes.

The app looks for the DCS-BIOS files in `Saved Games\DCS\Scripts\DCS-BIOS\doc\json` by itself. If it can't find them, choose the folder under **Appearance → General**.

## How to use it

### Overlay tab

The tab has three columns:

- **Add to the overlay:** switch between **DCS-BIOS values** and **Tools**.
- **On the overlay:** everything currently shown. Click one to edit it, or drag to reorder.
- **Edit:** the selected value's **Basics** (name, group, min/max, unit, color) and **Warnings and rules**.

### Tips for DCS-BIOS values

- Many gauges come through as a raw 0–65535 number. Set **Min** and **Max** to what the gauge reads at each end. For a fuel gauge reading 0 to 10,000 lb, enter `0` and `10000`.
- The **Raw** number at the top of the editor helps you check the scaling.
- `ALT_MSL_FT` reads about 0.26% high because of a DCS-BIOS conversion bug. Set its **Max** to `65363` to fix it. It's true altitude above sea level, so it can differ from your barometric altimeter.

### Bullseye and marks

You set these up straight from **Tools**. You don't need to add anything to the overlay first.

- **Bullseye:** paste the coordinates from the F10 map or the briefing, for example `N41 55.123 E041 51.456`, degrees-minutes-seconds or `41.9234, 41.8574`. You can also click **Use my position**.
- **Mark:** set a **Mark my position** hotkey, and optionally **Next mark**, then press it in flight. The list shows every mark with its bearing and range from you. You can rename marks, type coordinates, choose the active mark or delete marks.

Add Bullseye or Mark to the overlay only if you want the readout on screen. Bearings are magnetic by default, and you can switch them to true.

### Hotkeys

Click a hotkey button, then press a key, a combo or a joystick button. Esc cancels, and ✕ clears it.

- **They never block DCS.** The game still receives the key, so pick one DCS doesn't use, or a spare joystick button.
- **Joystick buttons 1–32 are supported.** Hat switches and higher buttons on large HOTAS bases aren't.
- **They work while DCS has focus.** The app doesn't need to be in front.

## Where your settings are saved

Everything is saved automatically to `dcs_overlay_config.json`, next to the exe. If that folder can't be written to, such as `Program Files`, settings go to `%APPDATA%\DCS Overlay` instead.

To move your setup to another PC, copy that file. To start from scratch, delete it.

## FAQ

**Can it get me kicked from a server, or is it cheating?**
It only shows data DCS-BIOS already exports, which is what cockpit builders use, and it never controls the aircraft. Some servers turn off position export. In that case bullseye and marks show `--`. Servers with integrity checks can also block DCS-BIOS itself, and then the app shows nothing. If in doubt, follow your server's rules.

**Why isn't the overlay showing over the game?**
Switch DCS to borderless or windowed. Also check that **Hide overlay** isn't active, and that "Hide the overlay when DCS isn't sending data" isn't hiding it because DCS-BIOS isn't running.

**The status says "Waiting for DCS".**
DCS-BIOS isn't sending data. Check that it's installed, that the `dofile` line is in `Saved Games\DCS\Scripts\Export.lua`, and that you're in the cockpit, not on the map or in the menu.

**It takes a second or two to start.**
That's normal. The single exe unpacks itself every time it starts.

**Does it work in VR?**
Not yet. The overlay is a desktop window, so it doesn't appear in the headset.

**Does it support MGRS?**
Not yet. Use latitude and longitude coordinates.

## Contributing

Bug reports and ideas are welcome in [Issues](../../issues). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

- [DCS-BIOS](https://github.com/DCS-Skunkworks/dcs-bios) by DCS-Skunkworks provides the cockpit data stream and control definitions this app reads.

This project is not affiliated with or endorsed by Eagle Dynamics. DCS World is a trademark of Eagle Dynamics SA.

## License

DCS Overlay is released under the [MIT License](LICENSE).

The exe also contains Python, Tcl/Tk, libffi and the PyInstaller bootloader, each under its own license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
