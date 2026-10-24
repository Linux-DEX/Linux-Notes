# Introduction

+ PyInstaller packs a Python application and all its modules into a single standalone executable.
+ handy for shipping tools as a one-file binary without installing Python everywhere.
+ Packed-on-disk artifacts are common in macOS/Linux malware families, so unpacking them in `.pyz` archives is part of RE work.
+ Reverse direction via `pyinstxtractor` (referenced below) pulls the original `.pyc` files out of a packed binary.

# Commands

1. **Build a one-file executable:**
```bash
$ pyinstaller --onefile myprogram.py
```

2. **Build with an icon or console suppressed:**
```bash
$ pyinstaller --onefile --windowed --icon app.ico myprogram.py
```

3. **Reveal a packed binary's internals:**
```bash
$ python3 pyinstxtractor.py malware.binary
```
+ The extracted directory contains `.pyc` files you can decompile with `uncompyle6` or `decompyle3`.

4. **Rebuild with upx compression:**
```bash
$ pyinstaller --onefile --upx-dir /usr/bin myprogram.py
```

## Options

+ `--onefile`: single bundled executable.
+ `--windowed`: suppress terminal window on GUI targets.
+ `--upx-dir <dir>`: enable UPX binary compression.
+ `--add-data "<src>:<dest>"`: bundle data assets.

## Notes

+ Install on Kali: `apt install pyinstaller` (or `pip3 install pyinstaller` for the latest).
+ Install on Arch: `pacman -S python-pyinstaller` (repo) or `yay -S pyinstaller` AUR for the latest pre-release.
+ Extract `.pyc` decompilation needs a matching Python version runtime vs. built (bytecode magic).
+ This is dual-use: distinct notes for "packer" and "unpacker" work in the same repo are fine.
