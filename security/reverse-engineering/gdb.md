# Introduction

+ gdb is the GNU debugger: the standard CLI debugger on Linux when source is available or not.
+ Supports breakpoints, step/stepi, memory inspection, register views, and a TUI with live disassembly.
+ Exploit development usually pairs gdb with a plugin: pwndbg or GEF.

# Commands

1. **Build a small target and start gdb:**
```bash
$ gcc -g -fno-stack-protector -o test test.c
$ gdb ./test
```
+ `-g` keeps debug symbols so gdb can show source lines and variable names.

2. **Run with gdb:**
```bash
$ run
```
+ Optionally pass args: `run AAAA` or `r < payload.txt`.

3. **Set breakpoints by symbol or address:**
```bash
$ break main
$ break *0x40116
```

4. **Disassemble, inspect memory, and show registers:**
```bash
$ disassemble main
$ x/4wx $rsp
$ x/16bx $rip
$ info registers
```
+ `x/nfaddr` formats: `w` words, `b` bytes, `s` strings, `i` instructions; `info registers` prints the full register set.

5. **Use the TUI with live asm and registers:**
```bash
$ layout asm
$ layout regs
```
+ `Ctrl-x a` toggles TUI; `layout src` for source view.

## Options

+ `-q`: start without the banner.
+ `-x <script>`: run a gdb script at startup (how GEF/pwndbg load).

## Notes

+ Install on Kali: `apt install gdb`.
+ Install on Arch: `pacman -S gdb`.
+ For exploit dev apply a plugin: GEF (`apt install gef`) or pwndbg (`git clone` + `source pwndbg/gdbinit`).
+ ASLR is off by default inside gdb; plan around it or use pwntools for consistent layouts.
+ Use `layout asm` plus `si` (step instruction) for gut-checking ROP/return addresses.
