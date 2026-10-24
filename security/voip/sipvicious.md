# Introduction

+ SIPVicious is a set of tools for auditing SIP-based VoIP systems (PBX, phones, gateways).
+ Includes svmap (device discovery), svwar (extension enumeration), svcrack (password brute force), svreport (report generation), svcrash (stops aggressive scanners).
+ Works over UDP/TCP SIP, useful for assessing what extension and credentials are exposed on a network.
+ Python rewrite (`sipvicious` package) is the modern version; classic Perl tools are deprecated.

# Commands

1. **Scan a network for SIP devices:**
```bash
$ svmap 192.168.1.0/24
```
+ Displays IP, port, SIP user agent of discovered extensions.

2. **Enumerate valid extensions on a PBX:**
```bash
$ svwar -e100-999 192.168.1.10
```
+ Probes the range 100-999 with REGISTER/INVITE-style probes.

3. **Brute force a password for an extension:**
```bash
$ svcrack -u100 -d pass.txt 192.168.1.10
```
+ `-d` uses a dictionary file; supports `-p` for a custom port.

4. **Generate a report from saved scan output:**
```bash
$ svreport -c scan.xml -f text
```

5. **Stop a misbehaving remote SIP scanner (defensive use):**
```bash
$ svcrash -A -s 192.168.1.50
```

## Options

+ `svmap --range 5060-5061` — scan multiple SIP ports.
+ `svwar -p 5061` — target a non default extension port.
+ `svcrack -c 20` — number of parallel attempts.
+ `svcrash -A` — auto-detect attacker, `-d` hard stop.

## Notes

+ Always get written authorization before scanning production VoIP infra.
+ Combine svmap + svwar + svcrack for the classic extension/credential audit chain.
+ On Kali: `apt install sipvicious`.
+ On Arch: `yay -S sipvicious` (AUR package).
+ Some PBXes ban IPs after failed REGISTER attempts — use throttling options.
+ The newer Python tool is invoked as `sipvicious map` / `sipvicious war` / `sipvicious crack` in some versions.
