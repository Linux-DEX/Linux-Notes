# Introduction

+ Capstone is a multi-architecture disassembly framework used by hundreds of tools (radare2, Ghidra plugins, pwntools, EDK...).
+ `cstool` is its hands-on CLI: paste hex bytes on one architecture and get readable instructions out.
+ Library-first design: Python/C bindings make scripted disassembly trivial (`pip install capstone`).
+ Covers x86, ARM/AArch64, MIPS, PowerPC, RISC-V, SPARC, and more, with fine-grained detail mode.

# Commands

1. **Disassemble x86 bytes:**
```bash
$ cstool x86 55 48 89 e5
```
+ `55` = `push rbp`, `48 89 e5` = `mov rbp, rsp`.

2. **Disassemble ARM bytes with detailed output:**
```bash
$ cstool -d arm a1 30 00 00 00
```

3. **Big-endian ARM:**
```bash
$ cstool armb 30 00 00 00
```

4. **Thumb mode and 64-bit variants:**
```bash
$ cstool thumb bd e8 f0 47
$ cstool x64 e8 f2 03 00 00
```

5. **Use capstone from Python instead of the CLI:**
```bash
$ python3 -c "from capstone import *; md = Cs(CS_ARCH_X86, CS_MODE_64); [print(ins.mnemonic, ins.op_str) for ins in md.disasm(b'\x55\x48\x89\xe5', 0)]"
```

## Options

+ `-d`: enable detail output (operand details, shifts, prefixes).
+ `x16` / `x32` / `x64`: force specific x86 modes.
+ `armb` / `armeb`: big-endian ARM variants; `thumb` uses the Thumb ISA.

## Notes

+ Install on Kali: `apt install capstone-tool` (and `python3-capstone` for bindings).
+ Install on Arch: `pacman -S capstone` or `pacman -S python-capstone` for the module.
+ `cstool -h` prints every supported arch/mode pair - hex strings are space-separated bytes.
+ For automated disassembly love, use the Python/C API instead of the CLI shell loops.
+ Works well chained with capstone-fed emulators: Unicorn for emulation is the sibling project.
