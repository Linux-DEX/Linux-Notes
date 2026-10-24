# Introduction
+ RainbowCrack is a rainbow-table based hash cracker that trades disk space for cracking speed.
+ Comes with `rtgen` (table generation), `rtsort` (sorting tables), and `rcrack`/`rcracki_mt` (lookup/cracking).
+ `rcracki_mt` supports indexed (funded) tables such as those from Free Rainbow Tables and is multi-threaded.

# Commands
1. **Crack a hash with raw rainbow tables:**
```bash
$ rcrack <dir> -l -h 5f4dcc3b5aa765d61d8327deb882cf99
```
+ `<dir>` holds the .rt tables, `-l` says a hash is being supplied on the command line, `-h` is the hash itself.

2. **Crack hashes from a file:**
```bash
$ rcrack <dir> -l -f hashes.txt
```

3. **Crack using indexed tables with multiple threads:**
```bash
$ rcracki_mt -f hashes.txt <dir>
```
+ Uses .rti (indexed) tables; `-t` boosts thread count.

4. **Generate a new rainbow table:**
```bash
$ rtgen md5 loweralpha 5 5 0 2400 240000 0 0 500
```
+ Parameters: hash, charset, min length, max length, table index, chain len, chain count, part index.

## Options
+ *-l*             : Run in list mode (hashes given on command line/file).
+ *-h <hash>*     : A specific hash to crack.
+ *-f <file>*     : Hash file input (one hash per line).
+ *-t <n>*         : Number of threads (rcracki_mt).
+ *<dir>*          : Directory containing rainbow tables.

## Notes
+ On Kali: `apt install rainbowcrack` (Kali repo).
+ On Arch: `yay -S rainbowcrack` (install via AUR).
+ Table space and quality matter more than CPU for rainbow attacks.
+ Best against simple passwords in small tables; poor for long/complex ones.
+ Fonts: `rtgen` tables for later lookups must be sorted with `rtsort` first.
