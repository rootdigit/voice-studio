# Third-party software in Root Digit Voice Studio

Root Digit Voice Studio is © 2026 Root Digit and licensed under the
[Root Digit Free Software Licence](https://rootdigit.com/legal/software-licence). It includes the open-source
components below, each under its own licence. Those licences apply to the components only, not to Root Digit Voice
Studio itself, and nothing in the Free Software Licence limits the rights they give you for those components.

| Component | Used for | Licence |
|---|---|---|
| [FFmpeg](https://ffmpeg.org) | Reading and writing audio and video files. Bundled as a separate program, run by the app. | GPL (this build includes x264). Source code: https://ffmpeg.org/download.html |
| [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) | Provides the FFmpeg program | BSD-2-Clause |
| [Python](https://www.python.org) | Runs the app | PSF License |
| [NumPy](https://numpy.org) | Audio math | BSD-3-Clause |
| [SciPy](https://scipy.org) | Filters and signal processing | BSD-3-Clause |
| [pyloudnorm](https://github.com/csteinmetz1/pyloudnorm) | Loudness measurement (ITU-R BS.1770) | MIT |
| [Flask](https://flask.palletsprojects.com) and Werkzeug, Jinja2, Click, itsdangerous, MarkupSafe, Blinker | The app's local page server | BSD-3-Clause (Blinker: MIT) |
| [pywebview](https://pywebview.flowrl.com) | The app window | BSD-3-Clause |
| [PyObjC](https://github.com/ronaldoussoren/pyobjc) (Mac) | Connects the window to macOS | MIT |
| [pythonnet](https://github.com/pythonnet/pythonnet) (Windows) | Connects the window to Windows (Edge WebView2) | MIT |
| [PyInstaller](https://pyinstaller.org) | Packages the app | GPL-2.0 with the bootloader exception, which allows any licence for the packaged app |
| [Inno Setup](https://jrsoftware.org/isinfo.php) (Windows) | The Windows installer | Inno Setup licence (free, including for commercial use) |

The full licence texts are on each project's website. Copies of these notices, and any source code that a licence
requires to be made available (such as FFmpeg's), can also be requested from Root Digit through the legal enquiry
route described in the [Free Software Licence](https://rootdigit.com/legal/software-licence).
