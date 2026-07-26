# PyPack V3 – GUI Tool for Building Python Executables

![PyPack Screenshot](https://github.com/Arianlavi/Pypack/blob/main/app.png?raw=true)

## Welcome

PyPack V3 is a graphical tool for turning Python projects into standalone executables, built on top of PyInstaller. It handles the parts of the PyInstaller workflow that tend to go wrong on real projects — import detection, Qt binding conflicts, output paths — and adds an optional built-in encryption layer for people who need to ship closed-source builds.

### Why PyPack

- **No command line required.** Point it at your project, click build, watch the log.
- **Reliable import detection.** V3 replaced the old `modulefinder`-based scanner with an AST-based one, fixing builds that used to fail on packages like tkinter.
- **Built-in source protection.** PyPack Crypt encrypts your project with a fresh AES-256 key on every build — no separate tool required, though PyArmor is still supported if you'd rather use that instead.
- **Handles messy real-world projects.** Subfolders, data files, custom icons, UPX compression, and now automatic handling of conflicting Qt bindings.

Quick start: [[Installation]] → [[Usage]]

### Main Features

- Project directory, entry script, custom icon (`.ico`), and app name selection
- One-file or one-folder builds, windowed or console
- UPX compression with automatic or custom path
- PyPack Crypt — AES-256-GCM encryption, unique key and container format per build
- PyArmor integration as an alternative obfuscation option
- Additional data files bundled alongside the executable
- Live build log with an accurate success/failure status
- Automatic detection and exclusion of conflicting Qt bindings (PyQt5/PyQt6/PySide)

See [[Features]] for details on each of these.

### What Changed in V3

If you used V2, the main things worth knowing: import detection is far more reliable now, `dist` always ends up next to your project even with encryption enabled, and the interface fits in a single window without scrolling. Full changelog is in the release notes for v3.0.

### License

MIT License free to use and modify.

### Support

Found a bug or have a request? [[Open an issue](https://github.com/Arianlavi/Pypack/issues)]

If PyPack saved you time and you'd like to support development: Bitcoin (`bc1q...`), Ethereum/USDT (`0x...`), Solana (`9...`) full addresses are in the main [[README](https://github.com/Arianlavi/Pypack#readme)]

---

[[Installation]] | [[Usage]] | [[Features]] | [[Contributing]]