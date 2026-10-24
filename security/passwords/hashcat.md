# Introduction
+ Hashcat is the world's fastest password recovery and cracking utility, using CPU and GPU (OpenCL / CUDA) to attack hashes.
+ It supports over 300 hash algorithms (MD5, SHA1, SHA256, bcrypt, NTLM, WPA-PBKDF2, etc.) and multiple attack modes:
  + dictionary, combinator, rule-based, mask, hybrid, and brute-force.
+ It is designed to be extremely fast, more efficient and versatile than John the Ripper, but John is easier for simple jobs.

## Basic Syntax
```bash
$ hashcat [options] -m <hash-type> -a <attack-mode> hashfile [wordlist|mask]
```

## Commands
1. **Show help and the full hash-type list:**
```bash
$ hashcat --help
$ hashcat -m 0 --help | less
```

2. **Crack a single MD5 hash with a wordlist (RockYou):**
```bash
$ hashcat -m 0 -a 0 '5f4dcc3b5aa765d61d8327deb882cf99' /usr/share/wordlists/rockyou.txt
```

3. **Crack hashes from a file with a wordlist:**
```bash
$ hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt
```

4. **Dictionary attack with rules (best64 rule set):**
```bash
$ hashcat -m 0 -a 0 hashes.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

5. **Mask attack — try all lowercase 8-character passwords:**
```bash
$ hashcat -m 0 -a 3 hashes.txt ?l?l?l?l?l?l?l?l
```

- builtin charsets: `?l` lower, `?u` upper, `?d` digits, `?s` symbols, `?a` all.

6. **Hybrid attack — wordlist with digits appended:**
```bash
$ hashcat -m 0 -a 6 hashes.txt rockyou.txt ?d?d
```

7. **Show already cracked passwords from the pot file:**
```bash
$ hashcat -m 0 hashes.txt --show
```

## Common Hash Types (`-m`)
| Mode | Algorithm |
| ---- | --------- |
| 0 | MD5 |
| 100 | SHA1 |
| 1400 | SHA256 |
| 1000 | NTLM (Windows) |
| 1800 | sha512crypt ($6$, shadow) |
| 3200 | bcrypt |
| 22000 | WPA-PBKDF2-PMKID+EAPOL |
| 18200 | Kerberos AS-REP |

## Notes
+ Save cracking sessions with `-s` / restore with `hashcat -S`, use `--status --status-timer=10` to watch progress.
+ On Arch, install `hashcat`; wordlists like RockYou are on Kali at `/usr/share/wordlists/rockyou.txt`.
+ Always test on your own hashes / passwords only.
