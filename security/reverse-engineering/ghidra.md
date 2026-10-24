# Introduction

+ Ghidra is the NSA's open-source software reverse engineering suite, released publicly in 2019.
+ Ships a disassembler, a built-in decompiler (C-like output), a scripting engine, and auto-analysis for dozens of architectures (x86, ARM, MIPS, PPC, ...).
+ Java-based: the same project runs on Linux, Windows, and macOS from one binary.
+ Free alternative to IDA Pro for CTF, malware, and firmware reversing work.

# Commands

1. **Launch the Ghidra GUI:**
```bash
$ ghidra
```
+ `ghidraRun` (shipped with the official release) does the same; both open the Front End where you manage projects.

2. **Create a project and import a binary (GUI flow):**
```bash
$ ghidra
```
+ Front End: `File > New Project` -> drag the binary in -> `File > Analyze` to run auto-analysis, then open the CodeBrowser.

3. **Run headless analysis and script the decompiler:**
```bash
$ analyzeHeadless /tmp/ghidra_proj proj1 -import ./binary -postScript ./decompile.py
```
+ Headless mode is ideal for batch-decompiling many samples without the GUI.

4. **Re-open an existing project from the CLI:**
```bash
$ analyzeHeadless /tmp/ghidra_proj proj1 -process ./binary -postScript ./decompile.py
```

## Options

+ `-import <file>`: import a binary into the headless project.
+ `-scriptPath <dir>`: add a directory where user scripts live.
+ `-postScript <name.py>`: script to run after analysis completes.

## Notes

+ Install on Kali: `apt install ghidra` (or grab a release zip + JDK from the official site).
+ Install on Arch: `pacman -S ghidra` or `yay -S ghidra-git` from the AUR.
+ Needs a modern JDK on Kali: `apt install openjdk-17-jdk`.
+ Speed up decompilation by limiting window size for huge binaries and letting auto-analysis finish first.
+ Scripts in Python (Jython/PyGhidra) or Java go under `~/.config/ghidra/scripts/` (Kali path may vary).
