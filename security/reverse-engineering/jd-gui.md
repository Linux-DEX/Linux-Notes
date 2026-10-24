# Introduction

+ JD-GUI is a standalone Java graphical decompiler that shows `.class` and `.jar` files as `.java` source.
+ Small, fast, and dependency-light - the quick "pop open a jar" tool between IDE-grade runs.
+ Older UI codebase, so it struggles with very new JVM bytecode (Java 12+) where CFR/FernFlower win.
+ Great next step after `dex2jar` converts an APK's classes into a jar.

# Commands

1. **Launch the GUI:**
```bash
$ jd-gui
```

2. **Open a jar file straight from the CLI:**
```bash
$ jd-gui app.jar
```

3. **Convert first, decompile second:**
```bash
$ d2j-dex2jar.sh app.apk
$ jd-gui app-dex2jar.jar
```

4. **Save all sources from the GUI:**
+ `File > Save All Sources` writes a `.zip` of decompiled `.java` files for grepping.

## Options

+ GUI-only tool: no CLI flags; use the menus (File, Search) to jump to classes/strings.
+ For headless runs, combine with `cfr`: `java -jar cfr.jar app.jar --outputdir out`.

## Notes

+ Install on Kali: `apt install jd-gui` (needs a JDK: `apt install default-jdk`).
+ Install on Arch: `yay -S jd-gui-bin` from the AUR.
+ `File > Save All Sources` is the practical bulk-export path - there is no command-line batch mode.
+ For obfuscated jars, prefer `bytecode-viewer` (CFR/FernFlower), or `jadx` for dex input.
+ Search box (`Ctrl+F`) only works per-open file; batch grep after saving the sources zip.
