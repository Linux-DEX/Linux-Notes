# Introduction
+ RSMangler takes a list of words (or OSINT-fed themes) and mangles them into many mutation candidates.
+ It applies common password mutations: leet swaps, case changes, reversals, append/prepend digits or years.
+ Useful for turning a handful of company or personal keywords into a targeted wordlist.

# Commands
1. **Mangle a wordlist from a file:**
```bash
$ rsmangler -f words.txt
```
+ Output goes to stdout; redirect it to a file to keep the list.

2. **Save the mangled wordlist:**
```bash
$ rsmangler -f words.txt > mangled.txt
```

3. **Feed words on the command line instead of a file:**
```bash
$ rsmangler -f word1 word2 word3 > mangled.txt
```

4. **Limit the maximum word length:**
```bash
$ rsmangler -f words.txt -m 12 > mangled.txt
```
+ `-m` skips candidates longer than 12 characters.

5. **Set a minimum length and a minimum entropy value:**
```bash
$ rsmangler -f words.txt -c 8 -e 1 > filtered.txt
```
+ `-c` minimum length, `-e` order/entropy filter to keep candidates readable.

6. **Disable a specific mangling transform:**
```bash
$ rsmangler -f words.txt --leet > tuned.txt
```

## Options
+ *-f <file|words>* : Input file of words, or words as arguments.
+ *-m <n>*          : Maximum word length to output (verbose flag for the "max" filter).
+ *-c <n>*          : Minimum word length to output.
+ *-e <n>*          : Minimum "entropy" filtering of output candidates.
+ *-n*              : Turn off original-word echo (do not keep the unmangled input).
+ *--leet*          : Apply leetspeak substitutions.
+ *-o <file>*       : Write output to a file instead of stdout.

## Notes
+ On Kali: `apt install rsmangler` (Kali repo).
+ On Arch: `yay -S rsmangler` (install via AUR).
+ Pipe the output into ceWL, pack, or john for rule-level iterations.
+ Small keyword lists explode quickly - keep `-m`/`-c` bounds in mind.
+ It mutatesCommon terms (reverse, leet, digits) that people actually use.
