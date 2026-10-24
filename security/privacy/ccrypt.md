# Introduction
+ ccrypt is a file encryption tool using **Rijndael (the AES cipher, 256-bit key)** — simple, standalone, no keyrings or containers.
+ It replaces the classic `crypt`/`ccrypt`-era tools: same trivial call pattern (`ccrypt file` to encrypt, `ccrypt -d` to decrypt), serious modern cipher.
+ Encrypted files get the `.cpt` extension; an old `.cpt` archive decrypts identically forever — no metadata, no headers beyond the ciphered content.
+ Good for "encrypt this evidence dump before scp'ing it" quickies, and plaintext-flag file archives; for whole-drive or directory trees see veracrypt/luks notes.

# Commands
1. **Encrypt a file (prompts twice for the passphrase, replaces the original):**
```bash
$ ccrypt report.txt
```
+ Result: `report.txt.cpt`; the plaintext file is removed after encryption.

2. **Decrypt a file:**
```bash
$ ccrypt -d report.txt.cpt
```
+ Prompts for the passphrase and removes the `.cpt` version after success.

3. **Encrypt/decrypt a copy so the original survives (copy-then-ccrypt idiom):**
```bash
$ cp report.txt report-backup.txt && ccrypt report-backup.txt
```
+ ccrypt replaces files by default — copy first when you need both the plaintext and the .cpt.

4. **Stream via stdin/stdout for pipes (decrypt to stdout with -c):**
```bash
$ tar czf - logs/ | ccrypt -k secretpass > logs.tgz.cpt
$ ccrypt -d -c -k secretpass logs.tgz.cpt | tar xzf -
```
+ Note: a passphrase on the command line is risky (shell history, `ps`) — prefer the interactive prompts.

5. **Verify a passphrase without writing anything:**
```bash
$ ccrypt -c report.txt.cpt | head -3
```
+ Cat mode decrypts to stdout only — ideal sanity check before batch decrypting.

6. **Verify with no output at all (-t is the test key mode):**
```bash
$ ccrypt -t report.txt.cpt
```

## Options
+ `-d` — decrypt mode (default action is encrypt).
+ `-c` — cat/decrypt to stdout, do not write or replace any file.
+ `-m FILE` — change key mode: re-encrypt in place with a new passphrase.
+ `-x SUF` — secondary key file extension (auxiliary/passkey for extra layers).
+ `-k KEY` — passphrase on the command line (visible in shell history & ps — avoid).
+ `-t` — test key only: exit 0 if correct, no file is touched.

## Notes
+ Install on Kali: `apt install ccrypt`. Arch: `pacman -S ccrypt`.
+ Wrong-tool check: not for every-boot encrypted disks (that's LUKS: see linux/luks) or hidden volumes — ccrypt is per-file.
+ AES-256 with a weak passphrase is still weak — generate a strong key; ccrypt applies no KDF stretch.
