# Introduction

+ Rec Studio is a console+GUI decompiler for Win32/Win64, Unix, and Linux x86 and x64 binaries.
+ Targets classic C-generated code; emits readable pseudo-C to help audit unstripped-from-symbols programs.
+ Available as a GUI (`recstudio`) and a CLI (`recstudio-cli`) for scripted runs.
+ Not a high-activity project: treat it as a lightweight alternative next to Ghidra's decompiler, not a replacement.

# Commands

1. **Decompile a binary in the CLI:**
```bash
$ recstudio-cli ./binary
```

2. **Open a binary in the GUI:**
```bash
$ recstudio ./binary
```

3. **Dump the whole program to text:**
```bash
$ recstudio-cli ./binary > decompiled.c
```

## Options

+ The CLI loads a binary and prints pseudo-C; capture the output to save the result.
+ The tool is menu/switch driven and works best on simple x86/x64 C binaries.

## Notes

+ Install on Kali: not in the standard repos - download from the Backer Street Software page and install the Linux build manually.
+ Install on Arch: check AUR with `yay -S recstudio`; otherwise run the upstream binary.
+ Old dependencies needed on modern distros: GTK in the GUI variant may need legacy X libs (`apt install libgtk2.0-0`).
+ Prefer `ghidra`/`rizin` when target binaries are modern or hardened; keep recstudio for legacy x86/Win32 CTF targets.
+ The CLI lacks much scripting glue; wrap it in cron/shell for batch jobs of a few binaries at a time.
