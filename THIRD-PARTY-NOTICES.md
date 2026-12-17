# Third-party software in Root Digit Voice Studio

Root Digit Voice Studio is © 2026 Root Digit Ltd and licensed under the
[Root Digit Free Software Licence](https://rootdigit.com/legal/software-licence). It includes the open-source
components below, each under its own licence. Those licences apply to the components only, not to Root Digit Voice
Studio itself, and nothing in the Free Software Licence limits the rights they give you for those components.

| Component | Used for | Licence |
|---|---|---|
| [FFmpeg](https://ffmpeg.org) | Reading and writing audio and video files. Bundled as a separate program, run by the app. | GPL (this build includes x264). Source code: https://ffmpeg.org/download.html |
| [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) | Provides the FFmpeg program | BSD-2-Clause |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) (by Hendrik Schröter) | AI voice isolation. Bundled as a separate program (version 0.5.6), run by the app. | MIT or Apache-2.0 |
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

## DeepFilterNet licence notice

DeepFilterNet is used under the MIT License (it is also offered under Apache-2.0):

Copyright (c) 2021 Hendrik Schröter

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
