# Common Troubleshooting

## Installation Errors
- **ModuleNotFoundError: customtkinter**: `pip install customtkinter`
- **PyInstaller not found**: `pip install pyinstaller`
- **PyPack Crypt fails immediately with a missing package error**: `pip install cryptography`

## Build Issues
- **Missing modules**: check the log install packages with pip. Note: `tkinter` itself isn't a pip package; on Windows/macOS it ships with Python, on Linux install it via your package manager (`sudo apt install python3-tk` on Debian/Ubuntu)
- **UPX error**: enter the correct UPX path or make sure `upx` is on your system PATH
- **PyArmor fail**: activate your PyArmor license (`pyarmor register`)
- **"Aborting build process due to attempt to collect multiple Qt bindings packages"**: your project imports both PyQt5 and PyQt6 (or PySide2/PySide6) somewhere, even in a `try/except` fallback. PyPack V3 detects this and excludes the extra one automatically if you're still hitting it, uninstall whichever binding you're not using from your environment
- **`ModuleNotFoundError` right after a PyPack Crypt build, for a module that used to work fine**: PyPack Crypt can only detect imports it can see statically in your source. If your code loads a module dynamically (`importlib.import_module(some_variable)`), add it manually as a hidden import isn't exposed in the UI yet for now, disable PyPack Crypt for that build or restructure the dynamic import as a normal `import` statement

## Testing the Exe
- Run the exe on another system – if it fails there but not on your machine, it's almost always a missing hidden import or a data file that wasn't bundled. Re-check the Extra Data Files list and the import scan output in the log
- If you're using PyPack Crypt and your app checks `__file__` for its exact `.py` extension anywhere, that check may behave differently post-encryption, since the underlying container extension is randomized per build

If unresolved, [[open an issue](https://github.com/Arianlavi/Pypack/issues)] with full logs.