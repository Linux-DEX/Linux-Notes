# Introduction

+ OllyDbg 1.10/2.0 is a classic x86 Windows user-mode debugger, the standard for buffer overflow RE in the 2000s.
+ Small footprint, mouse-driven breakpoints, tracing at instruction level, and a strong plugin ecosystem.
+ Not open source and Windows-only: on Kali/Arch run it via `wine`; it still works fine for classic CTF workflows.
+ Linux-native equivalent: edb-debugger; modern Windows equivalent: x64dbg.

# Commands

1. **Launch OllyDbg via wine:**
```bash
$ wine ollydbg.exe
```

2. **Load a target straight from the CLI:**
```bash
$ wine ollydbg.exe ./ShellCode/target.exe
```
+ OllyDbg accepts the binary path as its first argument.

3. **Enable DEP-friendly mode:**
+ Menu `File > Open` picks a PE binary, `F9` runs, `F2` toggles a breakpoint at the cursor.
+ `F7` step-in and `F8` step-over for instruction-by-instruction walks.

## Options

+ Comma open flags: `wine ollydbg2.exe -new` (fresh session version 2.x).
+ Command line and registry path can be forced for plugin loading: `wine ollydbg.exe -CP <dir>`.

## Notes

+ Install on Kali: not in apt repos, download from `ollydbg.de`; install wine first: `apt install wine wine32`.
+ Install on Arch: same, use `pacman -S wine` then run the exe with wine.
+ OllyDbg plugins (commandbar, phishing-style helpers) make 1.10 much nicer; load one instance at a time.
+ When 32-bit missing DLL errors appear, use `winetricks` to add `corefonts` or `mfc42`.
+ Prefer x64dbg for modern work; keep ollydbg only for legacy CVE/CTF walkthroughs that expect 1.10 screenshots.
