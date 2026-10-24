# Introduction
+ outguess is a command-line steganography tool embedding messages in **JPEG (c_file section/PNM**) with payload spread across statistical-detection-resistant DCT coefficients.
+ Its claim to fame: rewrites coefficients while preserving statistical-ish DCT histogram properties, making histograms and chi-squared eyesight harder — "the PDF fix" you'll meet in stego analysis papers.
+ Uses a symmetric **key** — extraction requires you to know the passphrase; 5 tabular compression models seed the embedding algorithm.
+ CLI-first (no GUI), works on .jpg and .ppm/.pnm files — the classic *steghide alternative* when stegseek fails to crack.

# Commands
1. **Try extracting a hidden message with the classic extract syntax:**
```bash
$ outguess -r file.jpg msg.txt
```
+ `-r` = retrieve: attempts the extraction; writes recovered plaintext to msg.txt.

2. **Hide a secret in a JPEG with a key:**
```bash
$ outguess -k s3cr3tkey -d msg.txt file.jpg file_stego.jpg
```
+ `-d FILE` is the data-file (the message to hide); first file is carrier, second is the output.

3. **Extract requiring the same key (locked otherwise):**
```bash
$ outguess -k s3cr3tkey -r file_stego.jpg msg.txt
```

4. **Hide a message in a fresh carrier copy (order: -k key, -d data, carrier, output):**
```bash
$ outguess -k s3cr3tkey -d msg.txt carrier.jpg carrier_stego.jpg
```
+ Capacity is an indication, not a guarantee — big payloads fail; keep the message well under the reported limit.

5. **Detect/extract attempt with NO key at all (if the message was embedded with no `-k`):**
```bash
$ outguess -r no-key-embed.jpg out.txt
```
+ Built-in default key path is empty — most published challenges embed with *some* key.

6. **Probe whether there's an outguess payload at all (a "statistical test"):**
```bash
$ outguess -r file.jpg /dev/null; echo "exit=$?"
```

## Options
+ `-d FILE` — embed the contents of FILE as the hidden message.
+ `-r FILE` — retrieve: extract the hidden message to FILE.
+ `-k KEY` — symmetric key used at embedding; extraction needs the identical key.

## Notes
+ Install on Kali: `apt install outguess`.
+ Arch: `pacman -S outguess` (community) — small C tool.
+ Only for 8-bit JPEGs and PNM/PNM-variant-sourced carriers; outguess embeds DCT label sets, not LSB, so steghide-extractors can't read it.
+ Cross-references in this repo: [[security/steganography/stegosuite]] (GUI family), [[security/steganography/stegsnow]] (text files), plus any steghide note — steghide and outguess are mutually incompatible formats anyway.
+ CTF pattern: no key → try `-r` bare; keyed → student-favorite list of "top used" common keys (carrier name, filename, challenge word, "outguess").
+ Order of arguments matters (carrier before output when embedding) — mis-ordered args are the #1 "it did nothing" beginner mistake.
