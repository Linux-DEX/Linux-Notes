# Introduction

- **mxcheck** is a quick scanner for SMTP server open-relay and MTA behaviour checks.
- Tests the classic relay scenarios (sending to a foreign domain), bogus HELO/spoofed from, and the full spammer test matrix.
- Also reads MTA banners and can do a quick report on server-version and protocol behaviour.

# Commands

1. **Basic check for the common relaying tests:**
```bash
$ mxcheck -t mail.target.com
```

2. **Check explicitly against relay acceptance (open-relay level):**
```bash
$ mxcheck -t mail.target.com -a
```
+ `-a` = aggressive mode, tests the full relay matrix (bogus host, relay attempts, spammer tricks).

3. **Check port + non-standard port:**
```bash
$ mxcheck -t mail.target.com -p 587
```

4. **Show detailed log:**
```bash
$ mxcheck -t mail.target.com -i -a
```
+ `-i` enables debug/verbose output; `-a` aggressive relay matrix.

5. **Save results:**
```bash
$ mxcheck -t mail.target.com -a -o relay_audit.txt
```

## Options

+ `-t HOST` — target SMTP server.
+ `-p PORT` — SMTP port (default 25, but try 465/587).
+ `-a` — aggressive/full open-relay wipe test matrix.
+ `-i` — verbose/debug output detail.
+ `-s [1|2]` — scan mode selection; `1` default banner test, `2` full matrix.
+ `-o FILE` — write results to a file.

## Notes

- Install (Kali): `apt install mxcheck` (preinstalled).
- Install (Arch): `yay -S mxcheck` (AUR) — built via CMake; verify `mxcheck --help` after install.
- Old tool (~2007); for modern coverage also try `nmap --script smtp-open-relay` or `swaks`.
- Use only against mail servers you're authorized to audit; many corporate hosts auto-flag "relay-scan".
- Combine with `smtp-user-enum` (find users) + `swaks` (craft delivery) for full end-to-end audit.
- Warning: always include `-a` even if you just want open-relay hidden spammers; default mode misses common cases.
