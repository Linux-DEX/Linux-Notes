# Introduction
+ readpe prints the structure of PE (Windows .exe/.dll) files: DOS/COFF/optional headers, sections, imports, exports and debug info.
+ It is the main utility of the pev toolkit and runs natively on Linux.
+ Useful for triage: it prints headers, sections and tables without opening the file in Windows.
+ The pev toolkit also ships pesec, pescan, pehash and rva2ofs for finer and coarser checks.

# Commands
1. **Dump the full structure of a PE file:**
```bash
$ readpe suspicious.exe
```

2. **Show only the section table:**
```bash
$ readpe -S suspicious.exe
```
+ Sections and their entropy flags quickly reveal packed or overlay-wrapped files.

3. **Show import and export tables:**
```bash
$ readpe -I suspicious.exe
$ readpe -E suspicious.exe
```
+ Imports hint at behaviour (network, injection); exports name the DLL's surface.

## Options
+ *-a*                : print all information
+ *-h dos|coff|optional* : show a single header table
+ *-S*                : show the section table
+ *-I*                : show the import table
+ *-E*                : show the export table

## Notes
+ On Kali: `apt install pev` (provides readpe, pesec, pescan, pehash, rva2ofs).
+ On Arch: `sudo pacman -S pev`.
+ pesec checks security features (ASLR/DEP), pescan looks for packing indicators, pehash hashes the file or sections.
+ Pair with strings/radare2 (see security/reverse-engineering/radare2.md) for full static analysis.
