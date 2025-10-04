# Common Troubleshooting

## Installation Errors
- **ModuleNotFoundError: customtkinter**: `pip install customtkinter`
- **PyInstaller not found**: `pip install pyinstaller`

## Build Issues
- **Missing modules**: Check the log – Install packages with pip (e.g., `pip install tkinter` if needed).
- **UPX error**: Enter the correct UPX path or use system PATH.
- **PyArmor fail**: Activate PyArmor license (`pyarmor register`).

## Testing the Exe
- Run the exe on another system – If it fails, add hidden imports manually (edit spec file).

If unresolved, [open an issue](https://github.com/Arianlavi/Pypack/issues) with full logs.