# Introduction

+ Bytecode Viewer is a lightweight Java GUI for studying Java class files, jars, and applets.
+ Runs multiple decompilers side by side (CFR, FernFlower, Procyon, and others) plus smali/baksmali and msk references.
+ Simple drag-and-drop flow for quick triage of suspicious Java code or obfuscated jars.
+ Also handy as a general-purpose class inspection panel alongside jd-gui.

# Commands

1. **Launch Bytecode Viewer:**
```bash
$ bytecode-viewer
```

2. **Load classes or a jar inside the GUI:**
+ `File > Add/Open` and select classes, a jar, or a dex.
+ The left pane picks a class; the right buttons switch between decompiler views.

3. **Run headless decompilation with one of the bundled engines:**
```bash
$ java -jar /usr/share/bytecode-viewer/BytecodeViewer.jar
```
+ Josh's CLI wrapper is not always packaged; the GUI is the primary supported interface.

## Options

+ Decompiler choice is a GUI dropdown: `CFR`, `FernFlower`, `Procyon`, `Krakatau`, `Smali`.
+ `Settings > Compile on save` helpful when editing smali inside the tool.

## Notes

+ Install on Kali: `apt install bytecode-viewer` (needs `default-jdk` on the side).
+ Install on Arch: `yay -S bytecode-viewer` from the AUR; upstream jar from GitHub also works after `pacman -S jre` install.
+ For best source output prefer `CFR`/`FernFlower` in the dropdown; switch to smali view to patch code.
+ If the tool crashes on huge jars, raise the JVM heap: `java -Xmx4g -jar BytecodeViewer.jar`.
+ Krakatau-based samples can be disabled in some Kali builds - that's normal, switch the dropdown to CFR.
