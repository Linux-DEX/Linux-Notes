# Introduction

+ GEF (GDB Enhanced Features) is a single-file gdb plugin aimed at exploit development.
+ Adds a rich context screen: registers, stack, disassembly, and heap views drawn every step.
+ Includes fuzz-relevant helpers: cyclic pattern create/offset, format-string detection, and ROP gadget search.
+ Loads through gdb's `-x` switch with zero recompilation.

# Commands

1. **Start gdb with GEF loaded on a target:**
```bash
$ gdb -q -x /usr/share/gef/gef.py ./binary
```
+ Alternatively `gdb -x $(command which gdbinit) ./binary` from packages that ship a `gdbinit` shim.

2. **Hook GEF into every gdb session permanently:**
```bash
$ echo "source /usr/share/gef/gef.py" >> ~/.gdbinit
```

3. **Generate a cyclic fuzzing pattern and resolve the offset:**
```bash
$ gef> pattern create 200
$ gef> pattern offset 0x61616161
$ gef> pattern offset $pc
```

4. **Get the context view and smart stack dump:**
```bash
$ gef> context registers
$ gef> context stack
$ gef> dps
```
+ `dps` prints an annotated pointer dump showing pointers, strings, and symbols.

5. **Explore the heap and memory map:**
```bash
$ gef> heap
$ gef> heap chunks
$ gef> vmmap
```

## Options

+ `context <regs|stack|code|source>`: toggle the context panes shown on each break.
+ `pattern create N` / `pattern offset <val>`: build a cyclic string / turn a crash value into an offset.
+ `dps`: "display pointers" - annotated stack/heap pointer list.

## Notes

+ Install on Kali: `apt install gef` (lands in `/usr/share/gef/`).
+ Install on Arch: `yay -S gef-git` from the AUR; it runs on top of base `gdb`.
+ Only one of GEF/pwndbg/PEDA should load per session - disable competing `~/.gdbinit` sources.
+ `pattern create` + `pattern offset` replaces metasploit's `pattern_create.rb` for offset hunting.
+ Combine with `set follow-fork-mode child` to trace forked network services.
