# Introduction
+ cisco-torch fingerprints Cisco systems across Telnet, SSH, Web (HTTP/HTTPS, IOS routers) and SNMP.
+ Unlike cisco-ocs it does NOT log in — it unmasks "what kind of Cisco is this, and is web management enabled?" for you to pick the next tool.
+ Screened by automatic detection: Telnet banners, SSH keys, specific HTTP `linksys/IOS` fingerprints, SNMP sysDescr requests.
+ Great pre-probe: it's noisy enough to confirm live boxes but only makes one simple request per protocol.

# Commands
1. **The do-everything fingerprint of a whole subnet:**
```bash
$ cisco-torch -A 192.168.0.0/24
```
+ `-A` = all protocols in parallel; prints per-host Telnet/SSH/WWW/SNMP findings.

2. **Just the HTTP web fingerprints (routers + IOS web admin):**
```bash
$ cisco-torch -w -H 192.168.0.0/24
```

3. **SNMP sweep to harvest device strings and model numbers:**
```bash
$ cisco-torch -s 192.168.0.0/24
```
+ Uses brute-force of standard community words plus `public`/`private` defaults.

4. **Fast banner grab on Telnet only:**
```bash
$ cisco-torch -t 192.168.0.5
```

5. **Dump results to a file for the report:**
```bash
$ cisco-torch -A -d 192.168.0.0/24 -o results.txt
```

## Options
+ `-A` — run all fingerprint modes (Telnet, SSH, WWW, SNMP) at once.
+ `-t` — Telnet-only fingerprint.
+ `-s` / `-S` — SNMP scan (`-S` also tries known default community strings).
+ `-w` / `-W` — WWW HTTP probe (plain / TLS variants).
+ `-d` — verbose debug log to STDOUT.
+ `-o FILE` — write results to file (plain text).
+ `-T SECONDS` — connection timeout per probe.

## Notes
+ Install on Kali: `apt install cisco-torch` (Perl with a bundled fingerprint DB).
+ Arch: no official package — clone the script from a Kali git mirror and run it directly with `perl`.
+ It is a fingerprinter, not a cracker: nothing authenticates beyond anonymous SNMP queries, and no config is pulled.
+ Combined Kali Cisco flow: `cisco-torch -A` → `cisco-ocs` for default creds → `copy-router-config.pl` via TFTP.
