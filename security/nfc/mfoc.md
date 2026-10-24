# Introduction
+ mfoc performs a "nested authentication" attack against Mifare Classic cards to recover all sector keys.
+ It exploits the crypto1 cipher by using one known/default key to derive the remaining ones, then dumps the full memory.
+ Output is the standard .mfd dump file used by `nfc-mfclassic` to write a clone card.

# Commands
1. **Recover keys and dump the whole card:**
```bash
$ mfoc -O dump.mfd
```
+ `-O` names the output dump file; mfoc first tries known default keys, then nests to recover the rest.

2. **Start with a key you already found (from mfcuk or a hex key):**
```bash
$ mfoc -k FFFFFFFFFFFF -O dump.mfd
```
+ `-k` seeds the attack with an explicitly known key; add multiple `{key_str}` options for more seeds.

3. **Key-file-based run (merge multiple dictionaries):**
```bash
$ mfoc -f /usr/share/mfc/keys.txt -O dump.mfd
```
+ `-f` feeds a key file describing known keys per sector.

## Options
+ *-O*        : final output file (the .mfd dump)
+ *-k*        : single known key hex to seed with
+ *-f*        : text file with known keys
+ *-i*        : NFC device to use (default auto)
+ *-P*        : probing/exhaustive mode setting (number of iterations)
+ *-T*        : timeout for nonce retries (ms)

# Notes
+ On Kali: `apt install mfoc`.
+ On Arch: install via AUR.
+ Using default keys (FFFF…) often cracks "factory" hotel/office badges in seconds — always try `mfoc` first before mfcuk's slow darkside.
+ The resulting .mfd can be written straight to a Magic Chinese card / UID-changeable blank with `nfc-mfclassic w a`.
+ Mifare Classic EV1 and Ultralight cards are not 1:1 vulnerable; combined mfcuk+mfoc covers most legacy deployment cases.
