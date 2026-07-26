# Installing PyPack V3

## Prerequisites
- Python 3.10 or higher.
- Git (for cloning).
- Optional: PyArmor (for obfuscation) and UPX (for compression)
- PyPack Crypt (built-in encryption) requires the `cryptography` package included in requirements.txt, no separate install needed.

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
   (Includes: pyinstaller, customtkinter, Pillow, cryptography full list in requirements.txt)
3. Run the application:
   ```
   python pypack.py
   ```

### Common Issues
- If PyArmor is not installed: `pip install pyarmor`
- If PyPack Crypt fails with a missing package error: `pip install cryptography`
- Download UPX from [[upx.github.io](https://upx.github.io/)] and enter its path in settings

If you encounter errors, check [[Troubleshooting](https://claude.ai/wiki/Troubleshooting)]