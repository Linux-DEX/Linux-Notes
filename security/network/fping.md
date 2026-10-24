# Introduction

- **fping** pings multiple hosts quickly and in parallel, with fine control over packet/timeout rates.
- Unlike `ping`, it sends packets in a rotating fashion and can loop over a whole range or host list.
- It is THE go-to for network sweeps: "give me all live hosts on a /24" in under a second.

# Commands

1. **Sweep a subnet, print only live IPs:**
```bash
$ fping -a -q -g 192.168.1.0/24 2>/dev/null
```
+ `-a` alive hosts, `-q` quiet, `-g` generate range from CIDR. `2>/dev/null` hides "unreachable" noise.

2. **Print stats too:**
```bash
$ fping -a -q -s -g 192.168.1.0/24 > alive.txt
```

3. **Retrieve list of IPs from a file:**
```bash
$ fping -a -q -f nmap_hosts.txt 2>/dev/null
```

4. **Aggressive sweep on the whole /16:**
```bash
$ fping -a -q -g 10.0.0.0/16 -i 5 2>/dev/null
```

5. **Print only unreachable hosts (e.g., detect blackholes):**
```bash
$ fping -u -q -g 192.168.1.0/24 2>&1 | grep -E "^ICMP"
```

## Options

+ `-a` — print only alive addresses.
+ `-q` — quiet — results mode, suppress per-ping chatter.
+ `-g CIDR` — generate a list from a CIDR or start/stop pair.
+ `-f FILE` — read the list of targets from a file.
+ `-i N` — interval between pings (in ms) / `-p N` for periodic mode.
+ `-u` — show unreachable hosts only.
+ `-s` — print summary stats (min/max/avg, total loss, scan time).

## Notes

- Install (Kali): `apt install fping` (preinstalled).
- Install (Arch): `pacman -S fping` (community repo).
- Don't abuse `-i` below ~5ms on real networks — you will be rate-limited by switches.
- Combine with `nmap` — use fping for host list, then `nmap -iL alive.txt -sV` for services.
- It is ICMP-only — IPv4/IPv6 both supported (use the `-6` switch to v6).
- Busy subnets may hide hosts that block ping — cross-check with ARP-based `arp-scan`.
