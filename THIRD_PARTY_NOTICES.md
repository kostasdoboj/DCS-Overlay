# Third-party notices

DCS Overlay's own code is under the [MIT License](LICENSE).

The Windows exe (`DCS Overlay.exe`) is built with PyInstaller, so it also contains the software listed below. Each part stays under its own license, and those full texts are in the [`licenses`](licenses) folder.

| Component | What it does in the exe | License | Full text |
|---|---|---|---|
| [Python](https://www.python.org/) | Runs the app | Python Software Foundation License | [PYTHON-LICENSE.txt](licenses/PYTHON-LICENSE.txt) |
| [Tcl/Tk](https://www.tcl-lang.org/) | Draws the window and the overlay (Tkinter) | Tcl/Tk License (BSD-style) | [TCL-TK-LICENSE.txt](licenses/TCL-TK-LICENSE.txt) |
| [libffi](https://github.com/libffi/libffi) | Lets Python call Windows functions (ctypes) | MIT | [LIBFFI-LICENSE.txt](licenses/LIBFFI-LICENSE.txt) |
| [PyInstaller](https://pyinstaller.org/) bootloader | Starts the exe and unpacks the app | GPL-2.0-or-later **with the Bootloader Exception** | [PYINSTALLER-LICENSE.txt](licenses/PYINSTALLER-LICENSE.txt) |
| Microsoft Visual C++ runtime (`vcruntime140.dll`) | Required by Python on Windows | Microsoft Visual C++ Redistributable license | Microsoft's terms allow it to ship with applications |

The **PyInstaller Bootloader Exception** allows the bootloader to be combined with any program and distributed under that program's own license. So bundling it doesn't put DCS Overlay under the GPL.

Depending on the Python version used to build the exe, Python's standard library can also bring along small libraries such as zlib, OpenSSL or Expat. Python's own `LICENSE.txt` from a Windows python.org install lists every one of those and their terms.

## Not included

- **[DCS-BIOS](https://github.com/DCS-Skunkworks/dcs-bios)** (GPL-3.0) isn't part of this repository or the exe. DCS Overlay only reads the data and control-definition files that DCS-BIOS installs on the player's own computer.
- **DCS World** is a trademark of Eagle Dynamics SA. This project is not affiliated with or endorsed by Eagle Dynamics.

## Icon

The DCS Overlay icon is original artwork made for this project and is covered by the project's MIT License.
