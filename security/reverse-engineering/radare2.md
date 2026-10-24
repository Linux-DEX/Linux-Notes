# Introduction
+ Radare2 is a complete, open-source reverse engineering framework — a set of Unix-like utilities for binary analysis, disassembly, debugging, binary patching and forensics.
+ It works well for analyzing ELF, PE, Mach-O and many firmware formats, and supports both static and dynamic analysis.
+ It is a shell-based tool (`r2`), with sub-commands prefixed by letters (`~` is grep, `?` is help) and is script-driven; also runs headless with `r2 -qc "..."`.

## Basic Syntax
```bash
$ r2 [options] <binary>
```

## Commands
1. **Help command inside r2:**
```bash
$ r2 /bin/ls
???
```

2. **Open a binary in analysis mode and list functions:**
```bash
$ r2 -A /bin/ls
[0x00000000]> afl
```

- `-A` runs automatic analysis at every level.

3. **Get help for a command group inside r2:**
```bash
[0x00000000]> ad?
```

- append `?` to any prefix to get help (`a?`, `d?`, `p?`, `w?` ...).

4. **List strings, sections and entrypoint:**
```bash
[0x00000000]> izz
[0x00000000]> iS
[0x00000000]> ie
```

5. **Disassemble main:**
```bash
[0x00000000]> s main
[0x00000000]> pdf
```

6. **Run the binary under the r2 debugger:**
```bash
$ r2 -d /bin/ls
[0x00000000]> db 0x00401166   # breakpoint
[0x00000000]> dc              # continue
[0x00000000]> dr              # registers
```

7. **Search for xrefs to a function / string:**
```bash
[0x00000000]> axt @ sym.printf
```

8. **Visual mode — the "graph" and hex editor views:**
```bash
[0x00000000]> V
```

- press `pP` to switch between visual modes, `q` to step out.

## Related Tools
| Command | Purpose |
| ------- | ------- |
| rahash2 | hashing a file |
| rafind2 | binary search for a pattern |
| rax2    | numeric / base conversion |
| radiff2 | diff binaries or functions |
| rabin2  | extract binary metadata (imports, symbols, libs) |
| rasm2   | assembler/disassembler for many archs |

## Notes
+ The learning curve is steep; use `-A` followed by `afl`, `pdf`, `izz` as the starting ritual.
+ Similar Kali tools: ghidra (GUI decompiler), objdump, gdb + pwndbg.
+ On Arch install `radare2` from pacman.
