# Changelog

## V3.0 (New)
- New AST-based import scanner, replacing modulefinder — fixes builds that used to fail silently on packages like tkinter.
- PyPack Crypt: built-in AES-256-GCM encryption, unique key and container format per build.
- Automatic detection and exclusion of conflicting Qt bindings (PyQt5/PyQt6/PySide2/PySide6).
- `dist`/`build` output now always written next to the project folder, even with encryption enabled.
- Build success/failure status now reflects the actual PyInstaller exit code.
- Custom App Name field — output executable no longer hardcoded to "Pypack".
- Redesigned single-window interface, no scrolling required.

## V2.0
- New UI with CustomTkinter (dark theme).
- Improved import detection.
- UPX path support.

## V1.0
- Initial version with PyInstaller base.

For releases: [[Releases](https://github.com/Arianlavi/Pypack/releases)]