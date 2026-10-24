# Introduction

- **onesixtyone** is a fast SNMP community-name brute-forcer targeting UDP port 161.
- Community strings serve as usernames/passwords for SNMP — they leak a LOT when guessed (defaults: `public`, `private`, `cisco`, etc).
- It sends concurrent requests to many hosts × many communities and stops on the first valid match — extremely efficient.
- Front-end for SNMP recon: once you have a community, hand off to `snmpwalk` / `snmp-check` / `braa`.

# Commands

1. **Brute force with a dictionary and host list:**
```bash
$ onesixtyone -c dictionary -i hosts.txt
```

2. **Default wordlist single-host scan:**
```bash
$ onesixtyone 192.168.1.10
```
+ Shipped `dict.txt` covers common community names.

3. **Custom community list against a subnet:**
```bash
$ onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt -o output.log 192.168.1.0/24
```

4. **Follow up with an actual walk once a community is found:**
```bash
$ snmpwalk -v 2c -c public 192.168.1.10
```

## Options

+ `-c FILE` — dictionary of community names to try.
+ `-i FILE` — input file with one target host (or CIDR) per line.
+ `-o FILE` — log results to file (nice for large sweeps).
+ `-d` — debug mode; shows packets/responses.
+ `-p PORT` — SNMP port (default 161).
+ `-w SECONDS` — wait (timeout) between retries.

## Notes

- Install (Kali): `apt install onesixtyone` (preinstalled).
- Install (Arch): `pacman -S onesixtyone` (community repo).
- Always grab a big wordlist from the `seclists` collection: `/usr/share/seclists/Discovery/SNMP/`.
- nmap's UDP scan is slow; `onesixtyone` is deliberately vastly faster for SNMP discovery.
- After getting a valid community string, immediately use `snmp-check`, `snmpwalk`, or `braa` for the deep dive.
- IPv6 targets may need manual handling: run `onesixtyone -i v6hosts.txt` with expanded addresses.
