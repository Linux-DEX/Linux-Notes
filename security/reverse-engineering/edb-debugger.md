# Introduction

+ edb-debugger (Evan's Debugger) is a Qt GUI debugger for Linux, comparable in feel to OllyDbg on Windows.
+ Supports attach/run, breakpoints, backtracing, memory view, and a plugin system.
+ Popular handoff tool between Windows cradling on ollydbg and Linux exploit RE work.
+ Ships with a core analysis engine written in C++ and fixes for common OllyDbg quirks.

# Commands

1. **Run a binary under edb:**
```bash
$ edb --run ./binary
```

2. **Attach to a running process:**
```bash
$ edb --attach 1234
```

3. **Start from the usual GUI mode:**
```bash
$ edb
```

4. **View memory maps and registers via GUI:**
+ Use the Debug tab for step-over, step-into, and run.
+ Memory view allows right-click edits; breakpoints set on double-click of lines in the Disassembly panel.

## Options

+ `--run <bin>`: start the binary under the debugger immediately.
+ `--attach <pid>`: attach to an existing process.
+ `--dump` / `-d`: dump core-style memory of a process at start.

## Notes

+ Install on Kali: `apt install edb-debugger`.
+ Install on Arch: `pacman -S edb` (in extra) or `yay -S edb-debugger-git` from the AUR.
+ Use it to reverse Linux binaries when the r2-style CLI feels too raw: it is more mouse-driven.
+ Linux mitigation annoyance: disable ASLR with `setarch -R /bin/sh` if testing sockets/heap.
+ Plugins go in `~/.config/edb/`; the symbol resolver works best with unstripped binaries.
