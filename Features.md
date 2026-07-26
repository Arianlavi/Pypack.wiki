# Features

## Project setup

- Project directory, entry script, icon, and app name, all set through file/folder pickers.
- Automatic, recursive scanning of the whole project tree no manual import list needed.

## Import detection

PyPack scans every `.py` file in your project using Python's `ast` module and collects the top-level imports. This replaced an earlier `modulefinder`-based approach that would silently drop packages it couldn't trace, tkinter being the most common casualty.

On top of the raw scan, a small set of known-tricky packages (tkinter, PIL, customtkinter) get their common submodules added automatically, since PyInstaller's static analysis can't see them once the entry point is the generated bootstrap (relevant when PyPack Crypt is enabled).

## Qt conflict handling

If a project imports more than one Qt binding PyQt5, PyQt6, PySide2, PySide6 PyPack detects it, keeps a single one, and explicitly excludes the rest via PyInstaller's module exclusion mechanism. This is the fix for the "Aborting build process due to attempt to collect multiple Qt bindings packages" error.

## PyPack Crypt

The built-in encryption engine. In short:

- Every `.py` file in the project is compiled to bytecode and encrypted with AES-256-GCM.
- The key is generated fresh per build nothing is reused across builds.
- The encrypted container's file extension, the staging folder name, and the internal variable and class names in the generated runtime loader are all randomized per build.
- Decryption happens in memory only, through a custom import hook, as each module is imported. Nothing decrypted ever touches disk.
- Each container is authenticated, so tampering with a sealed file causes it to fail to load rather than execute silently.

This is documented in more depth in the main [[README](https://github.com/Arianlavi/Pypack#readme)]

## PyArmor support

For anyone who prefers PyArmor's obfuscation over PyPack Crypt, or wants to use both, the option is still available as a checkbox in Build Options.

## Build options

- Onefile / Onedir
- Windowed / Console
- UPX compression, automatic PATH detection or custom path
- Custom app name and icon

## Extra data files

Bundle any file your app needs at runtime configs, assets, anything — alongside the automatic project scan.

## Build log and status

The log streams PyInstaller's actual output in real time, and the status indicator reflects the real exit code of the build rather than assuming success. If a build fails, you'll see it fail, not a success message followed by a missing executable.

## Reliable output paths

Regardless of whether PyPack Crypt is enabled (which internally stages your project into a temporary folder before building), the final `dist` and `build` folders always end up next to your original project directory.