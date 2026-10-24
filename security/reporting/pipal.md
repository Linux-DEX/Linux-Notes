# Introduction
+ Pipal is a password analyser — point it at a cracked (plain text) password list and it tells you what humans actually did.
+ It reports the top passwords, top base words, common dictionary words, and the most used substring combos in the dump.
+ It also aggregates patterns: lengths, lowercase/uppercase/numeric/special distributions, digit suffix conventions (year-behind, '1' padded).
+ Output doubles as guidance for the next mask/hybrid rule generation — write the report and tune hashcat at the same time.

# Commands
1. **Analyse a cracked password file:**
```bash
$ pipal cracked.txt
```
+ Prints the entire analysis (top 10 passwords, lengths, patterns, etc.) to stdout.

2. **Save a report file instead of stdout:**
```bash
$ pipal cracked.txt -o pipal-report
```
+ Drops `pipal-report_stats.txt` in the cwd.

3. **Trim the file to the N-most common before deep dive (fetch a target sample):**
```bash
$ head -n 5000 cracked.txt | pipal /dev/stdin
```

4. **Feed output of a fresh John crack straight through:**
```bash
$ john --show hashes.pot | cut -d: -f2 | pipal /dev/stdin
```

5. **Check digit-suffix rules for mask building:**
```bash
$ pipal cracked.txt | grep -A6 "digit"
```
+ If "123456" and "1987" dominate, pin masks like `?u?l?l?l?l?d?d?d?d?d?d?d` for the next round.

6. **Compare two engagements side by side manually:**
```bash
$ pipal site-a.txt | head -40 > a.stats
$ pipal site-b.txt | head -40 > b.stats
$ diff a.stats b.stats
```

## Options
+ `FILE` — one password per line (plain text, e.g. from john --show / hashcat --potfile).
+ `-o PREFIX` — write the statistics to PREFIX_stats.txt only.
+ `--cutoff N` — consider the top-N passwords (instead of a fixed percent) when printing top lists.
+ `--top N` — length of the top-N lists shown.
+ No input flags: no mask or rule generation — pair hashcat's `--debug-stdio` masks and pipal output.

## Notes
+ Install on Kali: `apt install pipal` (Python script; sometimes bundle name is `live-pipal` in very old Kali).
+ Arch: `yay -S pipal` from AUR (or run from https://github.com/leonteale/pipal, just `python3 pipal.py`).
+ Input hygiene: split cracked (postscript) text from usernames — `cut -d: -f2` from John output; Hashcat pots need `--show` fixup.
+ Key outputs for the tailored-hash next round: digit/character stats and the "top patterns" block (feed straight into hashcat masks/John incremental).
+ Due to tool age, UTF-8 limits and odd char sets can skew counts — sanity-check one heavily sampled line output.
