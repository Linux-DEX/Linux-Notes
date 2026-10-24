# Introduction

- **unicornscan** is an old but unique asynchronous TCP/UDP/ICMP scanner capable of extreme speed and unusual packet behavior.
- It uses its own userland TCP/IP stack, so it can fire SYN/ACK/FIN/NULL style scans that nmap cannot easily reproduce.
- Useful for evading basic detection or for odd UDP scans that other tools are slow at.
- Maintenance status: largely unmaintained (~2007-era) but still shipped with Kali; treat results as hints, verify with nmap.

# Commands

1. **Basic TCP scan of a subnet (SYN-style):**
```bash
$ unicornscan -mT 192.168.1.1/24
```
+ `-mT` = TCP scan module; add `-Iv` for verbose interface output.

2. **All ports on a single host with banners:**
```bash
$ sudo unicornscan -mT -i eth0 -r 300 host.com
```

3. **Fast UDP port scan (unicornscan's classic strength):**
```bash
$ sudo unicornscan -mU -v 10.0.0.1
```

4. **ICMP ping-style sweep:**
```bash
$ sudo unicornscan -mU -i ping 192.168.1.0/24
```

## Options

+ `-mT` / `-mU` / `-mI` — set module: TCP, UDP, ICMP.
+ `-i IFACE` — network interface to use.
+ `-r RATE` — packets per second (default ~300).
+ `-l` — log mode; combined with `-lf file` writes results to disk.
+ `-v` — verbose; `-vv` for very verbose per-packet logging.
+ `-p PORTS` — custom port list (e.g. `-p 80,443,445`).

## Notes

- Install (Kali): `apt install unicornscan` (preinstalled on most Kali builds).
- Install (Arch): `yay -S unicornscan` (AUR) or build from the classic unicornscan git.
- Needs raw sockets: run with `sudo` on Linux.
- Old codebase may not compile on modern glibc — prefer the Kali .deb if possible.
- Always confirm findings with a `nmap -sV -sU` sanity pass.
- Useful specifically for UDP scans at rates nmap won't reach.
