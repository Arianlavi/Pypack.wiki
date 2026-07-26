# Usage

## Basic build

1. **Project Dir** the folder containing your Python project. This can have as many subfolders as you want; PyPack scans the whole tree
2. **Entry Script** the `.py` file that actually starts your program
3. **App Name** optional. Leave it blank and it defaults to your project folder's name; set it if you want the executable named something else
4. **Icon** — optional `.ico` file for the executable.
5. Choose your build options (below), then click **Build Executable**.

The build log shows PyInstaller's real output as it runs. When it finishes, the executable is in `<your project>/dist`.

## Build options

- **One File** — bundles everything into a single `.exe`. Turn this off for a folder-based build (faster startup, more files).
- **Windowed** — no console window when the app runs. Turn this off (or enable Console) if your app prints to stdout and you want to see it.
- **Console** — forces a console window even for GUI apps, useful for debugging.
- **Use UPX** — compresses the final executable. Requires UPX to be installed and either on your PATH or pointed to via the UPX Path field.
- **PyArmor Obfuscation** — runs PyArmor on your code before packing. An alternative to PyPack Crypt below.

## PyPack Crypt

Enable this checkbox if you want your source code encrypted before it's packed. No extra configuration needed every build automatically gets its own encryption key. This can be combined with the other options above; it doesn't require Onefile or any particular icon/data setup.

A couple of things worth knowing before you rely on it:

- If your code loads modules dynamically by string (`importlib.import_module(some_variable)`), PyPack can't detect that import automatically. Add the module manually if you run into a `ModuleNotFoundError` after an encrypted build.
- If your app checks `__file__` for its `.py` extension or does anything path-sensitive based on the source file's exact name, that logic may behave differently after encryption, since the underlying file extension changes per build.
- Anything imported from outside the project folder (e.g. via `sys.path.append` to some other directory) won't be picked up by the encryption step keep your project self-contained.

See the main [[README](https://github.com/Arianlavi/Pypack#readme)] for more detail on how the encryption itself works.

## Extra data files

If your app needs files at runtime that live outside your project folder or you just want to add specific files rather than relying on the automatic project scan use **Add File** in the Extra Data Files section. These are bundled alongside the executable and extracted next to it (or into the temp folder, in Onefile mode) when your app runs.

## Qt projects

If your project imports both PyQt5 and PyQt6 (or PySide equivalents) anywhere including in a `try/except` fallback PyPack will detect the conflict, keep one binding, and exclude the other automatically so the build doesn't fail. If you know exactly which one you want, it's still cleaner to uninstall the one you're not using from your environment.

## Troubleshooting

**Missing module warnings in the log** these mean a package your code imports isn't installed in the environment PyPack is running from. Install it with `pip install <name>` and rebuild.

**Build fails with a PyInstaller error** read the log; PyInstaller's own error messages are usually specific about what went wrong (missing hook, missing binary, etc.).

**`dist` looks empty or has old files** PyPack always writes to `<project>/dist`. If you're not seeing what you expect, check the log for whether the build actually succeeded — a failed build won't produce a new executable.