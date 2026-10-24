# Introduction
+ bopscrk is a candidate wordlist generator that builds passwords from lyrics, quotes or personal keywords.
+ It applies transformations such as case changes, leetspeak substitution, and appends numbers or special characters.
+ It can craft word combinations from multiple supplied words and optionally pull related lyrics from the web.
+ Written by the boopkit authors, geared toward targeted (personally-motivated) password attacks.

# Commands
1. **Run in interactive mode:**
```bash
$ bopscrk -i
```
+ Prompts for base words, choices of transformations, and output file.

2. **Supply base words and save to a file:**
```bash
$ bopscrk -i -w alice,wonderland,1999 -o out.txt
```
+ `-w` takes a comma-separated list of words to derive candidates from.

3. **Generate combinations of the base words:**
```bash
$ bopscrk -i -w alice,wonderland -b -o combos.txt
```
+ `-b` builds word combos like `aliceWonderland` or `Wonderland1999`.

4. **Apply leetspeak and case transformations:**
```bash
$ bopscrk -i -w alice --leet --case
```

5. **Include related lyrics fetched from a lyrics provider:**
```bash
$ bopscrk -i -w alice -l
```
+ `-l` tells bopscrk to augment the list with lyric-derived words.

## Options
+ *-i*             : Interactive mode (set base words, masks, and transformations by prompt).
+ *-w, --words*    : Comma-separated base words.
+ *-b, --combos*   : Combine base words in many ways.
+ *-l, --lyrics*   : Include related lyric words from online lyric sources.
+ *--leet*         : Apply leetspeak substitutions (a->4, e->3, ...).
+ *--case*         : Case variations (lower, upper, first-cap).
+ *-o, --output*   : Write final wordlist to a file.

## Notes
+ On Kali: `apt install bopscrk` (Kali repository).
+ On Arch: `yay -S bopscrk` (install via AUR).
+ Best used when you know personal details (band names, years, pets) from OSINT.
+ Feed output to hashcat/john/medusa like any other wordlist.
+ Requires internet only when using the lyrics-fetching option.
