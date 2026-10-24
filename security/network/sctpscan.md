# Introduction

- **sctpscan** is a specialized tool for scanning hosts that support the SCTP protocol (Stream Control Transmission Protocol, RFC 4960).
- SCTP is common in telecom signaling (SIGTRAN), SS7 gateways, and some LTE core equipment — rarely covered by mainstream scanners.
- Useful during audits of telco/telecom gear or niche services that run over ports like 2904, 2905, 444 (S1AP) etc.

# Commands

1. **Scan a simple wildcard subnet:**
```bash
$ sctpscan -r 192.168.1.*
```
+ `-r` = range; wildcard expansion handled by the shell.

2. **Scan specific ports only:**
```bash
$ sctpscan -r 192.168.1.0/24 -p 2904,2905
```

3. **Verbose probe with custom INIT payload:**
```bash
$ sctpscan -r 192.168.1.1 -vv
```

## Options

+ `-r` — target range (IP, wildcard, or CIDR-like list).
+ `-p` — list of SCTP ports to probe.
+ `-v` / `-vv` — increase verbosity.
+ `-n` — number of retries per host.

## Notes

- Install (Kali): `apt install sctpscan` (in Kali repos).
- Install (Arch): `yay -S sctpscan` or build from https://github.com/pfisterer/sctpscan.
- Old tool — recompile with modern gcc is usually still fine.
- Telecom vendors (Sigtran/S1AP stacks) are the real target — expect minimal results on typical corporate LANs.
- Pair with `nmap -sY` (nmap's own SCTP scan) to cross-check.
