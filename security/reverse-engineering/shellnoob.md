# Introduction

+ ShellNoob is a shellcode writing toolkit. It is one Python script.
+ It converts shellcode between formats: `asm`, `obj`, `bin`, `hex`, `c`, `python`, `bash`, and more.
+ It has an interactive mode that converts an assembly instruction to its opcode bytes, and back. This helps when certain bytes are not allowed in the shellcode.
+ It supports AT&T and Intel syntax, and 32-bit and 64-bit modes.
+ It can look up syscall numbers, constants, and error numbers.
+ It has small patch plugins: patch a file, patch a virtual address, and remove `fork()` calls from an executable.
+ Use it only for code and targets that you are authorized to test.

# How it works

```
 asm / obj / bin / hex / c / python   --->  shellnoob  --->  asm / obj / exe / bin / hex / c / python / bash / ruby / pretty / safeasm / completec
                                         |
                                         +-- interactive asm <-> opcode
                                         +-- get syscall number / constant / errno
                                         +-- compile and run under strace or gdb (--to-strace / --to-gdb)
                                         +-- patch plugins (--file-patch / --vm-patch / --fork-nopper)
```

+ ShellNoob uses `gcc`, `as`, and `objdump` to assemble and disassemble. Install `binutils` and a C compiler first.
+ The default syntax is AT&T. Add `--intel` for Intel syntax. The default mode is 32-bit. Add `--64` for 64-bit.
+ It can read from standard input and write to standard output. Use `-` as the file name.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install shellnoob
```

2. **Show the help:**
```bash
$ shellnoob -h
```

3. **Open the interactive assembler mode:**
```bash
$ shellnoob -i --to-opcode
```
+ Type an instruction and see its bytes:
```text
>> xchg %eax, %esp
xchg %eax, %esp ~> 94
>> ret
ret ~> c3
```
+ Type `quit` or press `Ctrl+C` to exit.

4. **Open the interactive disassembler mode:**
```bash
$ shellnoob -i --to-asm
```

5. **Use Intel syntax and 64-bit mode:**
```bash
$ shellnoob -i --to-opcode --intel --64
```

6. **Convert an assembly file to C:**
```bash
$ shellnoob --from-asm shell.asm --to-c > shell.c
```

7. **Convert a binary file to hex:**
```bash
$ shellnoob --from-bin shell.bin --to-hex > shell.hex
```

8. **Read from stdin and write to stdout:**
```bash
$ echo '\x90\x90\xc3' | shellnoob --from-bin - --to-asm -
```

9. **Look up a syscall number:**
```bash
$ shellnoob --get-sysnum 1
```

10. **Look up a constant or an errno:**
```bash
$ shellnoob --get-const O_CREAT
$ shellnoob --get-strerror 2
```

11. **Compile and run the shellcode under strace:**
```bash
$ shellnoob --from-asm shell.asm --to-bin out.bin --to-strace
```

12. **Compile and run the shellcode under gdb:**
```bash
$ shellnoob --from-asm shell.asm --to-bin out.bin --to-gdb
```

13. **Remove `fork()` calls from an executable (plugin):**
```bash
$ shellnoob --fork-nopper ./sample
```

## Formats

+ Input formats: `asm`, `obj`, `bin`, `hex`, `c`, `shellstorm`.
+ Output formats: `asm`, `obj`, `exe`, `bin`, `hex`, `c`, `completec`, `python`, `bash`, `ruby`, `pretty`, `safeasm`.
+ All input-to-output combinations are supported.

## Options

+ `--from-<format>` / `--to-<format>` — set the input and output format.
+ `-` — read from stdin or write to stdout.
+ `-i [--to-asm | --to-opcode]` — interactive mode.
+ `-c` — prepend a breakpoint (only on supported platforms).
+ `--64` — 64-bit mode. The default is 32-bit.
+ `--intel` — Intel syntax. The default is AT&T syntax.
+ `-q` — quiet mode.
+ `-v`, `-vv`, `-vvv` — more verbose output.
+ `--get-const <const>` / `--get-sysnum <num>` / `--get-strerror <errno>` — look up values.
+ `--to-strace` / `--to-gdb` — compile and run under strace or gdb.
+ `--file-patch <exe> <offset> <hex>` — patch file bytes.
+ `--vm-patch <exe> <address> <hex>` — patch a virtual address.
+ `--fork-nopper <exe>` — replace `fork()` calls with NOPs.
+ `--install` / `--uninstall` — copy the script to a standard path or remove it.

## Notes

+ Kali: `sudo apt install shellnoob`.
+ Arch: use the AUR, or clone `github.com/med0x2e/shellnoob` (or the upstream repo that your package points to) and run the script directly.
+ The conversion tools need `gcc`, `as`, and `objdump`. Check them with `which gcc as objdump`.
+ ShellNoob is an old tool with small updates. It works well for quick byte checks and format conversion. For large projects, use a current assembler and a disassembler such as `radare2`, `rizin`, or `ghidra`.
+ `--to-strace` and `--to-gdb` run the generated code. Use them only in a lab.
+ Byte-safe shellcode is a puzzle of its own: check for null bytes, newline bytes, and bad-character sets with the `pretty` and `safeasm` output.
