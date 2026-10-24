# Introduction
+ stegsnow is a whitespace steganography tool ("steganoGRAPHY over SNOW", from the konst fork of SNOW): hide messages in a text file by tweaking **whitespace only**.
+ The trick: tabs on line ends and newlines/spaces get permuted so that the visible text stays identical; eyeball doesn't see it, `diff` is the only way.
+ Optional compression (RFC1561-style) and a passphrase-based ICEn encryption layer on top of the store.
+ _"steganograpHY"_ — perfect delivery trick when output redirected to what looks like a plain report or config dump.

# Commands
1. **Hide a secret inside a text file with a passphrase, keep constant:**
```bash
$ stegsnow -C -p secret123 -m "my hidden message" visible.txt out_stego.txt
```
+ `-C` = compress the payload first; `-p` = passphrase; `-m` = the message.

2. **Extract the payload (requires the same passphrase & flags):**
```bash
$ stegsnow -C -p secret123 out_stego.txt
```
+ Order-alike options to the write were: -C and -p need matching on both sides.

3. **Hide a prefix line in an innocent-looking file (whitespace-only no-ASCII visibility):**
```bash
$ echo "Quarterly report" > base.txt
$ stegsnow -m "pass: hunter2" -C base.txt bugged.txt
```
+ Compare with `diff base.txt bugged.txt` — you'll see the whitespace deltas only.

4. **Hiding an arbitrarily huge file (-f for reading message from a file):**
```bash
$ stegsnow -C -f secrets.txt -p secure base.txt bugged.txt
```
+ `-f FILE` reads the secret from a file — for bigger payloads than a shell arg fits.

5. **Decode with no password given (positional file order differs — locked):**
```bash
$ stegsnow -C bugged.txt
```
+ The tool doesn't know a passphrase was used; it outputs the data unencrypted-looking (fails on bytes) — this only works when -p wasn't applied.

## Options
+ `-m MESSAGE` — the hidden message to embed (inline).
+ `-f FILE` — read the hidden message from a file instead.
+ `-p PASS` — passphrase: enables the built-in ICE-style encryption on the payload.
+ `-C` — compress the payload before embedding (more capacity, different result decode-side).
+ `-h` — hide only at line ends (tab-based mode; changes how trailing whitespace encodes).
+ Positional args: `stegsnow [opts] [infile [outfile]]` — two files = write, one file = read.

## Notes
+ Install on Kali: `apt install stegsnow` (in the kali-tools-stego packages).
+ Arch: `yay -S stegsnow` (AUR) — tiny C tool, compiles instantly; the upstream gives a comparable SNOW `snow` binary too.
+ Capacity is low: a few bytes per line — for big payloads compress (-C) or use image/audio-based stego tools instead.
+ Cross-ref in this repo: [[security/steganography/stegosuite]] for the GUI toolkit, outguess/steghide for image-based embedding.
+ Detection: `diff -u` or any whitespace-aware/beautify diff makes the carrier obvious; still effective against casual `cat`/mail readers.
