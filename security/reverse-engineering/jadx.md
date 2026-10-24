# Introduction

+ jadx decompiles Android DEX bytecode (APK/AAR/JAR/dex) into readable Java source.
+ BSD-licensed Java tool; bundles a full CLI (`jadx`) and a GUI (`jadx-gui`).
+ Fastest "what does this app actually do" tool before any dynamic analysis.

# Commands

1. **Open an APK in the GUI:**
```bash
$ jadx-gui app.apk
```

2. **Decompile to Java files on disk:**
```bash
$ jadx -d out app.apk
```
+ Output lands in `out/sources/` (java) and `out/resources/` (assets, xml, manifest).

3. **Decompile a split dex or jar:**
```bash
$ jadx -d out classes3.dex
$ jadx -d out lib.jar
```

4. **Search for a keyword across the decompiled sources:**
```bash
$ grep -R "api.key" out/sources/
```

## Options

+ `-d <dir>`: destination directory.
+ `-j N`: number of threads/raw jobs (default CPU count).
+ `--deobf`: rename obfuscated classes/methods to readable `C0123a`-style names.
+ `--no-res`: skip resource decoding, faster decompile of code only.

## Notes

+ Install on Kali: `apt install jadx`.
+ Install on Arch: `pacman -S jadx` (ships both `jadx` and `jadx-gui`).
+ On obfuscated apps, run `--deobf` first, then re-grep or reopen in `jadx-gui`.
+ Requires a modern JDK: `apt install default-jdk` on minimal installs.
+ Pair with `apktool` when you need resources/smali instead of Java; Pair with `dex2jar` if you want to re-use a decompiled jar in IDE tools.
