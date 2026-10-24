# Introduction

+ Cutter is the official GUI for rizin (formerly for radare2).
+ Combines disassembly, graph view, decompiler, and hexdump in one window, no CLI memorization required.
+ Good first step when radare2/rizin looks too intimidating; familiar interface for IDA users.
+ Cross-platform, Qt-based, and scriptable with Python/JS.

# Commands

1. **Launch Cutter:**
```bash
$ cutter
```

2. **Open a binary from the CLI:**
```bash
$ cutter ./binary
```
+ New Project dialog: leave defaults for analysis on load.

3. **Run analysis and inspect via Console:**
+ Graph view shows xrefs nicely; the Console tab accepts the full set of rizin commands.
+ Decompiler view needs the `rz-ghidra` plugin package installed.

## Options

+ `-A`: set the auto-analysis level when loading from the command line.
+ `-i <script.py>`: run a Python script inside Cutter at startup (GUI-only feature).
+ `--no-plugins`: run without plugins for troubleshooting a broken install.

## Notes

+ Install on Kali: `apt install cutter`.
+ Install on Arch: `pacman -S cutter` (uses rizin backend).
+ Install the decompiler plugin: `apt install rz-ghidra`.
+ Keyboard shortcut `j` jumps to an address or symbol; `x` shows cross references.
+ Large binaries: analysis happens after the confirm dialog; the status bar tracks progress.
