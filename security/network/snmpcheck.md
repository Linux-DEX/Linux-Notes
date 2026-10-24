# Introduction

- **snmp-check** is an SNMP scanner that walks OID trees, extracts info (system name, interfaces, processes, users, connections), and can brute-force community strings.
- Today SNMPv2c is still very common and often has default community strings like `public`, `private`, `cisco`, `admin`, `manager`.
- Extracted data can range from disk/free space to network interfaces, user lists, and running services — a roadmap for lateral movement.
- Ideal second/third step after nmap confirms UDP/161 open (SNMP is UDP; nmap -sU to confirm).

# Commands

1. **Walk a target with default community:**
```bash
$ snmp-check 192.168.1.10 -c public
```

2. **Bulk inspect one specific OID subtree:**
```bash
$ snmp-check 192.168.1.10 -c public -o .1.3.6.1.2.1.2.2.1.2
```

3. **Brute-force the community string from a wordlist:**
```bash
$ snmp-check 192.168.1.10 -c community.txt -d
```
+ `-d` = dictionary mode / brute force.

4. **Enumerate Windows user list and processes:**
```bash
$ snmp-check 192.168.1.10 -c public --users --processes
```

## Options

+ `-c` — community string (or, with `-d`, wordlist file).
+ `-p` / `--port` — SNMP port (default 161 UDP).
+ `-o` — walk a specific OID.
+ `--users` `--processes` `--connections` `--devices` `--storage` — specific enumeration modules.
+ `-v` — SNMP version (1, 2, 3).
+ `-d` — "dictionary" mode: brute force the community from a file.

## Notes

- Install (Kali): `apt install snmp-check` (preinstalled — part of `snmpcheck-tools`).
- Install (Arch): `pacman -S snmp-check-git` (AUR) or build from https://github.com/mateuszk87/Pown-Pwn.
- Always asks which version: default is `1`; add `-v 2` for SNMPv2c.
- Community names: always try `public`, `private`, `cisco`, `default`, `monitor`.
- Combine with `onesixtyone` for fast community brute force, then `snmpwalk`/`snmp-check` for the walk.
- Great data source for Windows usernames, network shares and web-app accounts in isolation.
