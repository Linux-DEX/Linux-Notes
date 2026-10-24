# Introduction
+ TrueCrack brute-forces passwords of TrueCrypt-encrypted volumes (headers).
+ Supports dictionary and brute-force attacks against hidden or outer volumes.
+ Runs on CPU only: slow by modern standards, but simple and stable.

# Commands
1. **Crack a volume with a wordlist:**
```bash
$ truecrack -t volume.tc -w list.txt
```

2. **Use a different hash function for the volume header:**
```bash
$ truecrack -t volume.tc -w list.txt -m ripemd160
```
+ `-m` picks the PRF/hash: `ripemd160` (default), `sha512`, `whirlpool`.

3. **Brute-force letters only, up to 8 characters:**
```bash
$ truecrack -t volume.tc -w /dev/null --bruteforce --maxlength 8 --charset abcdef
```

4. **Crack a keyfile-protected volume:**
```bash
$ truecrack -t volume.tc -w list.txt -k keyfile.bin
```
+ `-k` supplies a keyfile paired with each password candidate.

5. **Target the hidden volume inside a container:**
```bash
$ truecrack -t volume.tc -w list.txt -h
```
+ `-h` says the password being guessed belongs to the hidden volume.

## Options
+ *-t <volume>*      : Path to the TrueCrypt volume file/device.
+ *-w <file>*        : Wordlist of password candidates.
+ *-m <mode>*        : Hash mode: ripemd160, sha512, whirlpool.
+ *-k <keyfile>*     : Keyfile to combine with each password.
+ *-h*               : Attack the hidden volume instead of the outer one.
+ *--bruteforce*     : Generate candidates from a charset instead of a list.
+ *--charset <set>*  : Characters to sweep in brute-force mode.
+ *--maxlength <n>*  : Maximum candidate length in brute-force mode.

## Notes
+ On Kali: `apt install truecrack` (Kali repo).
+ On Arch: `yay -S truecrack` (install via AUR).
+ Slow CPU-only tool: prefer `hashcat -m 13711` (TRUECRYPT SHA512) or VeraCrypt-aware tools for speed.
+ Groks only TrueCrypt volumes; VeraCrypt (newer format) needs other tooling.
+ A copy of the volume header is enough for offline cracking - no need for the whole disk.
