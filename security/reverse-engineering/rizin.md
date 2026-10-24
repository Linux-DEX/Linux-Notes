# Introduction

+ rizin is a fork of radare2 with a cleaner architecture and scripting-friendly UX.
+ Provides disassembly, analysis, decompilation (with rz-ghidra), binary diffing, and core-to-core APIs.
+ Command syntax is close to radare2 but with renamed tools (`rz-` prefixes instead of `r2-`).
+ Good when you want radare2 power with saner defaults and less cryptic output.

# Commands

1. **Open a binary with analysis on load:**
```bash
$ rizin -A /bin/ls
```

2. **List functions then disassemble one:**
```bash
$ afl
$ pdf @main
```
+ `afl` = analyze function list, `pdf` = disassemble function with comments.

3. **Check strings and symbols:**
```bash
$ izz~password
$ is
```

4. **Hexdump the entry point:**
```bash
$ px 32 @ entry0
```

5. **Inspect cross-references:**
```bash
$ axt @ sym.printf
```

## Options

+ `-A`: run AAA analysis (functions, xrefs) on load.
+ `-w`: open in write mode (patch binaries).
+ `-d <arg>`: attach/rizin itself as debugger (`-d 1234` or `-d ./binary`).
+ `-q`: quiet mode, run commands then exit (`-qc "pdf main"`).

## Notes

+ Install on Kali: `apt install rizin` (the Cutter GUI uses rizin as backend).
+ Install on Arch: `pacman -S rizin`.
+ Add decompilation with `rz-ghidra` (`apt install rz-ghidra` / AUR) then use `pdg`.
+ Prefer `rizin` over plain r2 when teaching; commands map 1:1 to the classic radare2 ones.
+ Headless scripting: `rzpipe` bindings for Python make batch analysis pipelines.
