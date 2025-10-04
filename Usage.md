# PyPack Usage Guide

## Quick Start
1. Run the app: `python pypack.py`
2. **Project Directory**: Select your Python project folder.
3. **Entry Script**: Select the main .py file (e.g., main.py).
4. **Icon File**: Optional – Upload a .ico file.
5. **UPX Path**: If you have UPX, enter its path.
6. **Additional Data Files**: Add extra files (JSON, images).
7. Check options:
   - **Onefile**: Single exe file.
   - **Windowed**: No console (for GUI apps).
   - **Console**: With console for debugging.
   - **Use UPX**: Compression.
   - **Obfuscate with PyArmor**: Code protection.
8. Click **Build EXE** – Monitor the log in the bottom window.
9. The final exe is built in the `dist/` folder.

### Example: Building an Exe from a Simple Script
Assume your project has a `hello.py` file importing tkinter:
- Directory: `/path/to/project`
- Script: `hello.py`
- Options: Onefile + Windowed
- Build: Exe ready!

### Output
- Success: "Build completed successfully" in the log.
- Files: dist/hello.exe (and spec file for rebuild).

For more details: [Features](/wiki/Features)