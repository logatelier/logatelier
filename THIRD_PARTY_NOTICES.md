# Third-party notices

LogAtelier itself is under the Apache License 2.0 (see
[LICENSE](LICENSE) and [NOTICE](NOTICE)). This file lists every part made by others that a
built copy of the app for Windows (the portable zip) carries, with its
license; the copy's `licenses/` folder holds the full texts. The Linux
packages (development builds, the AppImage and the .deb) carry these too,
and besides them libraries of the system they were built on, and the
AppImage its start-up runtime: those are not listed here yet. Running from
source carries no obligations beyond the app's own license.

| Component | License | Notes |
| --- | --- | --- |
| **PySide6** (and the Qt it bundles: the Core, GUI, Widgets, Network, D-Bus, SVG, Serial Port and XML modules) | LGPLv3 | Unmodified, and not compiled into the app: its Qt and PySide6 files sit in the copy's folder as files of their own, so each can be replaced with another build of them, as LGPLv3 allows. Texts: `licenses/LGPL-3.0.txt`, with `licenses/GPL-3.0.txt`, which it builds on. The exact version and a link to its matching source: `licenses/NOTICE-versions.txt`. |
| **qframelesswindow** (pip name `PySideSix-Frameless-Window`) | LGPLv3 | As PySide6 above; its version and source link are in `licenses/NOTICE-versions.txt` too. |
| **Python** (the interpreter the app runs on) and the libraries it brings: OpenSSL, libffi, bzip2, xz (liblzma), Zstandard, expat, mpdecimal, zlib | PSF License 2.0; OpenSSL Apache-2.0; libffi and expat MIT; bzip2, Zstandard and mpdecimal BSD-style; zlib's own licence; xz public domain / 0BSD | Unmodified. Texts: `licenses/python/LICENSE.txt` and `licenses/python/license.html`, from the very Python the copy carries. |
| **PyInstaller's bootloader** (the start-up part of the program, `LogAtelier.exe` and its Linux and macOS equivalents) | GPL 2.0 or later, with PyInstaller's Bootloader Exception | Unmodified. The exception lets any program embed the bootloader and be distributed on its own terms, with no restriction from the bootloader's license, so nothing further is owed. Text: `COPYING.txt` in PyInstaller's own source. |
| **Microsoft Visual C++ runtime** (`vcruntime140*.dll`, `msvcp140*.dll`, Windows builds) | Microsoft's redistribution terms | Redistributable files as Python and PySide6 ship them, unmodified. Conditions: "Additional Conditions for this Windows binary build" in `licenses/python/LICENSE.txt`. |
| **pywin32** (Windows calls for the window frame, used by the app and by qframelesswindow; Windows builds) | PSF License | Unmodified. Text: `licenses/pywin32-License.txt`. |
| **qrcode** (QR-code generation for wireless-adb pairing) | BSD | Unmodified. Text: `licenses/qrcode-LICENSE`. |
| **openpyxl** (writes the Memory page's Save to Excel workbooks) and its **et-xmlfile** dependency | MIT; et-xmlfile also carries code from Python's standard library under the PSF License | Unmodified. Texts: `licenses/openpyxl-LICENCE.rst`, `licenses/et-xmlfile-LICENCE.rst` and `licenses/et-xmlfile-LICENCE.python`. |
| **Rust crates compiled into the app's engine** (`flx_engine.dll`; `libflx_engine.so` on Linux, `libflx_engine.dylib` on macOS): adler2 2.0.1, aho-corasick 1.1.5, arrayvec 0.7.8, bit-set 0.8.0, bit-vec 0.8.0, fancy-regex 0.20.2, itoa 1.0.18, libc 0.2.189 (Linux and macOS only, under memmap2), memchr 2.8.3, memmap2 0.9.11, miniz_oxide 0.9.1, regex 1.13.1, regex-automata 0.4.18, regex-syntax 0.8.11, serde_spanned 1.1.3, toml 1.2.3+spec-1.1.0, toml_datetime 1.1.3+spec-1.1.0, toml_parser 1.1.7+spec-1.1.0, unicode-width 0.2.2, vt100 0.16.2, vte 0.15.0, winnow 1.0.5 | MIT, or MIT / Apache-2.0 / Unlicense / Zlib / 0BSD at the user's choice (per crate) | Linked statically, unmodified, except vt100: built from the engine's copy of it (`native/vendor/vt100`), which also counts the rows it drops and takes the older alternate screen (mode 1047), each changed line marked. Each crate's own licence files: `licenses/rust/`. |
| **Inter** (`Inter-Variable.ttf`) | SIL Open Font License 1.1 | Text: `licenses/OFL-Inter.txt`. |
| **JetBrains Mono** (`JetBrainsMono-Variable.ttf`) | SIL Open Font License 1.1 | Text: `licenses/OFL-JetBrainsMono.txt`. |
| **Cascadia Mono** (`CascadiaMono.ttf`) | SIL Open Font License 1.1 | Text: `licenses/OFL-CascadiaMono.txt`. The log's own face; JetBrains Mono above is the fallback behind it. |
| **Phosphor icons** (the app's icons, tinted to its theme) | MIT | Text: `licenses/LICENSE-phosphor.txt`. |
| **Android Studio's Logcat icon** (`logcat-regular.svg`, the cat shown for logcat tabs), Copyright (C) 2025 The Android Open Source Project, from [JetBrains/android](https://github.com/JetBrains/android) `artwork/resources/studio/icons/shell/tool-windows/logcat.svg` | Apache 2.0 | Modified: its one colour is replaced with the theme's (`currentColor`); the drawing is unchanged, and the file keeps its copyright header with a note saying so. Text: `licenses/LICENSE-apache-2.0.txt`. Only the drawing is used: no Google or Android Studio name or mark stands for this app. |

Not included:

- **adb (Android platform-tools)**: the app uses your own; a copy of the
  app never carries one.
- The app's other icons and all of its own code are original.
