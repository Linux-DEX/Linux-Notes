# Introduction
+ fcrackzip cracks password-protected zip archives using brute force or a wordlist.
+ It is small, fast, and C-based, ideal when only the zip password is unknown.
+ Can run dictionary, standard brute-force, or pattern-based attacks.

# Commands
1. **Crack a zip with a wordlist:**
```bash
$ fcrackzip -u -p pass.txt data.zip
```
+ `-p` takes the wordlist file, `-u` unpacks each candidate to actually verify decryption.

2. **Benchmark cracking speed:**
```bash
$ fcrackzip -b -c a -l 1-4 -v data.zip
```
+ `-b` is brute-force mode, `-c a` tests lowercase letters only, `-v` shows progress.

3. **Brute force a digit-only PIN of 4-6 digits:**
```bash
$ fcrackzip -u -b -c 1 -l 4-6 data.zip
```
+ `-c 1` limits the charset to digits (0-9).

4. **Search a restricted charset with a known prefix:**
```bash
$ fcrackzip -u -b -c a -p kent -l 5-8 data.zip
```
+ `-p` with `-b` supplies the fixed prefix, and `-l` the length range.

5. **Run a full speed benchmark to gauge throughput:**
```bash
$ fcrackzip --benchmark
```
+ Prints jobs/sec for each method without opening any file.

## Options
+ *-u*            : Verify each guess by actually decrypting, reducing false positives.
+ *-p <file|str>* : Password wordlist, or the fixed prefix string in brute-force mode.
+ *-b*            : Enable brute-force mode (charset sweep).
+ *-c <set>*      : Charset string mask: `a`=lower, `A`=upper, `1`=digits, `*`=symbols.
+ *-l <min-max>*  : Length range of passwords to try.
+ *-v*            : Verbose output with progress.
+ *--benchmark*   : Measure performance.

## Notes
+ On Kali: `apt install fcrackzip`.
+ On Arch: `pacman -S fcrackzip` (in community/extra).
+ Always pass `-u`; without it fcrackzip may print incorrect candidates.
+ AES-encrypted zips (created by 7-Zip in AES mode) need other tools; fcrackzip is for classic zip crypto.
+ For modern AES zips, tools like `hashcat -m 13600` or `john --format=PKZIP` work better.
