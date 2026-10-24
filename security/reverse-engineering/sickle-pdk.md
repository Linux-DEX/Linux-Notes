# Introduction

+ sickle is a multi-architecture shellcode/payload builder and packer used in exploit dev.
+ Generates raw syscalls-based payloads (execve, adduser, bind/reverse shells...) and encodes them in hex, c, python, or raw formats.
+ Comes with "executors": tiny test loaders that exec and debug the produced shellcode so you validate bytes before shipping them into an exploit.
+ Short focused tool - a lab utility, not a framework like msfvenom.

# Commands

1. **List available architectures and payloads:**
```bash
$ sickle -l x86 -p 1 -f hex
```
+ Swap `-l` over modules like `x86`, `x64`, `arm`.

2. **Generate an execve payload in hex:**
```bash
$ sickle -l linux/x86 -s execve -f hex -p 1
```

3. **Test generated shellcode with the built-in executor:**
```bash
$ sickle -l linux/x86 -s execve -t -d
```
+ `-t` runs the executor; `-d` enables gdb-friendly debugging of the stub.

4. **Pack bytes into different languages:**
```bash
$ sickle -l linux/x86 -s execve -f c
$ sickle -l linux/x86 -s execve -f python
```

## Options

+ `-l <arch/mod>`: architecture/module selection.
+ `-p <num>`: payload id or parameter variation.
+ `-f <fmt>`: output format (`hex`, `raw`, `c`, `python`...).
+ `-t`: execute the shellcode using a bundled executor stub.
+ `-d`: debug mode while executing (gdb wrapper).

## Notes

+ Install on Kali: check `apt search sickle`; the tool is packaged in Kali's exploit-dev section, otherwise clone `github.com/wetw0rk/sickle`.
+ Install on Arch: no repo package - clone upstream and run via `pacman -S python` + script.
+ Always test shellcode inside a VM/jail with `sickle -t` before embedding in real exploits.
+ Complements msfvenom: sickle gives raw hand-forgeable bytes, msfvenom gives staged/encoder-heavy payloads.
+ Use `objdump -D -M intel` on the stub executor to trace what memory layout the payload expects.
