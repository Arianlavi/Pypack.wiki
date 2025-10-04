# Installing PyPack V2

## Prerequisites
- Python 3.7 or higher.
- Git (for cloning).
- Optional: PyArmor (for obfuscation) and UPX (for compression).

## Installation Steps
1. Clone the repository:
   ```
   git clone https://github.com/Arianlavi/Pypack.git
   cd Pypack
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
   (Includes: pyinstaller, customtkinter, Pillow – full list in requirements.txt)

3. Run the application:
   ```
   python pypack.py
   ```

### Common Issues
- If PyArmor is not installed: `pip install pyarmor`.
- Download UPX from [upx.github.io](https://upx.github.io) and enter its path in settings.

If you encounter errors, check [Troubleshooting](/wiki/Troubleshooting).
