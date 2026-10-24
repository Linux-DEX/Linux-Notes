# Introduction
+ libfreefare is a higher-level library built on top of libnfc, exposing friendly functions per-tag (Mifare Classic, Ultralight, DESFire).
+ Ships small CLI utilities such as `mifare-classic-format`, `mifare-classic-read-and-write` and `mifare-desfire-*` so common card chores don't need C code.
+ Handles authentication/keys for you where plain libnfc tools make you supply them manually.

# Commands
1. **Format a Mifare Classic card back to factory state:**
```bash
$ mifare-classic-format a
```
+ `a` uses key A for authentication; pass `b` for key B — all MAD (Mifare Application Directory) sectors are wiped to empty.

2. **Read and write data blocks:**
```bash
$ mifare-classic-read-and-write a
```
+ Interactive tool — it walks the card, authenticates per block and lets you copy or write data.

3. **Work with Mifare DESFire EV1 tags:**
```bash
$ mifare-desfire-info
```
+ Same blueprint: `mifare-desfire-*` commands handle application listing, key changes and file reading.

## Options
+ *a / b*   : use key A or key B for authentication in mifare-classic tools
+ *-e*      : echo commands
+ *-v*      : verbose, print detailed card data

# Notes
+ On Kali: `apt install libfreefare-bin` (or `libfreefare0` plus the examples package).
+ On Arch: install via AUR (`libfreefare`), it's built against libnfc.
+ `libnfc` must be present; these tools are simply nicer wrappers around it.
+ Formatting with `mifare-classic-format` is irreversible for that instance of the data — take an `nfc-mfclassic r` dump first if you care.
+ For pre-programmed MAD cards, mifare-classic-format refuses unless you give the right MAD key (`-m`).
