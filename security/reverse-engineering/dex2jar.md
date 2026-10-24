# Introduction

+ dex2jar converts Dalvik EXEcutable (dex) files from APKs into Java class jar files.
+ Lets you feed APK classes into Java-level decompilers, IDEs, or bytecode analysis tools that only read jars.
+ Ships a whole family of `d2j-*` wrappers (d2j-dex2jar, d2j-jasmin, d2j-smali...).
+ Older than jadx but still the go-to when you need jar-level tooling instead of one-shot Java source.

# Commands

1. **Convert an APK to a jar:**
```bash
$ d2j-dex2jar.sh app.apk
```
+ Produces `app-dex2jar.jar` in the current directory.

2. **Specify a custom output file:**
```bash
$ d2j-dex2jar.sh -f -o app.jar app.apk
```

3. **Convert a bare classes.dex:**
```bash
$ d2j-dex2jar.sh classes.dex
```

4. **Feed the jar to a decompiler or bytecode viewer:**
```bash
$ jd-gui app.jar
```

## Options

+ `-f`: force overwrite of an existing output jar.
+ `-o <file>`: explicit output jar path.
+ `--no-debug-info`: strip line-number/local-variable info for smaller output.

## Notes

+ Install on Kali: `apt install dex2jar` (scripts land in PATH as `d2j-dex2jar.sh` etc.).
+ Install on Arch: `pacman -S dex2jar` or `yay -S dex2jar` from the AUR.
+ If a dex is newer than dex2jar's parser supports, fall back to `jadx` - it handles Android 12+ dex better.
+ Class version issues on the jar side are usually a stale JDK: use a current default JDK on Kali after `apt install default-jdk`.
+ For higher fidelity source, prefer `jadx`; dex2jar output is best consumed by `jd-gui`/`bytecode-viewer` or bytecode analysis libs.
