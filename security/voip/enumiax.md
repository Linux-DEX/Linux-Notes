# Introduction

+ enumIAX is a username enumeration tool for Asterisk's IAX (Inter-Asterisk eXchange) protocol.
+ Brute forces IAX2 usernames/account IDs against an Asterisk server — a step most auditors forget alongside SIP checks.
+ Small C tool, classic Kali staple for old Asterisk deployments still exposing UDP 4569.

# Commands

1. **Enumerate usernames from a dictionary file:**
```bash
$ enumiax -d users.txt 192.168.1.10
```

2. **Enumerate with a character-range (prefix) pattern:**
```bash
$ enumiax -M 6 -m 3 192.168.1.10
```
+ `-m` min length, `-M` max length for generated strings.

3. **Enumerate a single specific name:**
```bash
$ enumiax -u bob 192.168.1.10
```

4. **Add a delay between requests (stealth / rate control):**
```bash
$ enumiax -d users.txt -D 100 192.168.1.10
```

## Options

+ `-d file` — dictionary wordlist.
+ `-u name` — single user to check.
+ `-m N` / `-M N` — min/max length of generated names.
+ `-D ms` — delay between attempts.
+ `-v` — verbose output.

## Notes

+ Targets UDP port 4569 (IAX2); confirm it's open first with nmap (`nmap -sU -p 4569 host`).
+ Enumerated usernames feed directly into IAX credential attacks / Asterisk config review.
+ On Kali: `apt install enumiax`.
+ On Arch: `yay -S enumiax` (AUR).
+ Modern Asterisk should have `iax.conf` caller/id requirements; still common on legacy boxes.
