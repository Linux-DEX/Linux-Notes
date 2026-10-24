# Introduction
+ crunch generates wordlists based on character sets and length patterns, entirely offline.
+ It can build every combination of a charset between min and max length.
+ Supports templates with fixed characters, and can pipe output or split it across files.

# Commands
1. **Generate all lowercase combinations of length 6-8 into a file:**
```bash
$ crunch 6 8 abcdefghijklmnopqrstuvwxyz -o list.txt
```
+ First number is minimum length, second is maximum; the last argument is the character set.

2. **Send output through stdout (for piping):**
```bash
$ crunch 4 4 abcdefg | aircrack-ng cap.pcap -w -
```

3. **Split output into files of a set size:**
```bash
$ crunch 8 8 abcdefghijklmnopqrstuvwxyz -o START -f charset.lst mixalpha -b 20mb
```
+ `-o START` begins chunked output, `-b` limits file size (units: kb/mb/gb).

4. **Use a template pattern:**
```bash
$ crunch 8 8 -t passw@rd%%
```
+ In `-t`, `@` = lowercase, `,` = uppercase, `%` = digits, `^` = symbols, letters are literals.

5. **Limit duplicate characters:**
```bash
$ crunch 5 5 abcdefghhhh -d 2 -o dup.txt
```
+ `-d 2` means a character may repeat at most 2 times in a row.

6. **Invert the generation order:**
```bash
$ crunch 6 6 abcdefgh -i
```
+ `-i` inverts so later charset positions change fastest.

## Options
+ *-t <pattern>*    : Template-mixed chars; @,%^ as lowercase/digit/symbol placeholders.
+ *-d <n>*          : Maximum consecutive duplicate characters.
+ *-o START/<file>* : Output file or chunked output starting at START.
+ *-b <size>*       : Max size per output file when chunking.
+ *-f <file> <set>* : Read charset from a charset.lst file (like the bundled one).
+ *-i*              : Invert the permutation order.
+ *-l*              : Escape literal @,%^ characters in a `-t` pattern.
+ *-c <n>*          : Number of lines per file when using `-u`/chunks.

## Notes
+ On Kali: `apt install crunch` (usually preinstalled).
+ On Arch: `pacman -S crunch` (available from the extra/community repos via BlackArch).
+ Wordlists grow combinatorially: estimate size before generating full ranges.
+ Pipe to stdout instead of writing files when a tool accepts a stream.
+ Prefer real-world lists (rockyou, SecLists) before raw brute-force generation.
