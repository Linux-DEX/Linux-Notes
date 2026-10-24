# Introduction
+ libnfc is the standard Linux library for talking to NFC/RFID contactless readers (ACR122, PN532, SCL3711 …).
+ Ships CLI tools like `nfc-list`, `nfc-poll` and the `nfc-mfclassic` / `nfc-mfultralite` pair for reading and writing Mifare cards.
+ Writing a full .mfd dump to a block of a Mifare Classic card is the typical "clone a badge" workflow.

# Commands
1. **List connected NFC readers:**
```bash
$ nfc-list
```
+ Shows the reader settings, its capabilities and any tag already in the field.

2. **Read a Mifare Classic card to a dump file:**
```bash
$ nfc-mfclassic r a dump.mfd dump.mfd
```
+ `r` = read, `a` = use key A (or `b` for key B); the same file passed twice is used as a template for missing keys.

3. **Write a dump back to a blank Mifare Classic card:**
```bash
$ nfc-mfclassic w a blankcard.mfd dump.mfd
```
+ `w` writes the container to the card from the dump file, overwriting sector data per the same authentication keys.

4. **Poll and get tag UID/type:**
```bash
$ nfc-poll
```
+ Handy quick check to confirm a card is being read before running heavier attacks.

## Options
+ *r / w*      : read or write the tag
+ *a / b*      : authenticate using the Key-A or Key-B stored in the key-file
+ *dump.mfd*   : raw 1 KB/4 KB binary dump file from the card
+ *-v*         : verbose dump output including block contents
+ *-f*         : force operation on certain read/write paths

# Notes
+ On Kali: `apt install libnfc-bin libnfc-examples` (libnfc itself drops in as a dependency).
+ On Arch: `pacman -S libnfc` plus `libnfc-examples`.
+ `nfc-mfclassic` needs valid keys for every sector it touches; get them with `mfoc` or `mfcuk` first.
+ Don't forget the reader firmware: ACR122U usually needs the PCSC daemon off (`systemctl stop pcscd`) since libnfc wants exclusive access.
+ Mifare Classic is a 1-byte-per-block flash layout: any dump written back is a 1:1 clone, so double-check what you overwrite — UID sectors are often read-only.
