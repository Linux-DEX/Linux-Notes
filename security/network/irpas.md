# Introduction

- **IRPAS** (Internetwork Routing Protocol Attack Suite) is a bundle of Cisco/routing-focused attack and audit tools by FX/Phenoelit.
- Includes `ass` (Autonomous System Scanner) for discovering/testing BGP+path routing setup, `cdp` for CDP packet sniffer, `igrp`, `HSRP`, IRS scanner, `nth-packet` a la ICMP.
- Main use cases: auditing internal Cisco gear, poisoning routing protocols, and looking at routing setups.
- Older toolkit (Phenoelit, ~2003-era) — still relevant for large enterprises with visible internal routing.

# Commands

1. **Autonomous System Scanner (`ass`) — enumerate AS + routing info from the network:**
```bash
$ sudo ass -i eth0 -D -m
```
+ `-D` activates discovery, `-m` monitors passive routing announcements.

2. **CDP scanner (Cisco Discovery Protocol enumeration):**
```bash
$ sudo cdp -p eth0
```
+ Sniffs CDP packets on an Ethernet interface to gather router/switch identity info.

3. **Send a spoofed CDP packet (lab use only):**
```bash
$ sudo cdp -i eth0 -n
```

4. **IGRP route injection (IGRP routing protocol tools):**
```bash
$ sudo igrp -i eth0 -n ASNUM
```

5. **HSRP passive detection (Virtual gateway takeover audit):**
```bash
$ sudo hsrp -i eth0
```

## Options

+ `ass` — `-i IFACE` source interface, `-D` discovery mode, `-m` monitor routing protocol flood.
+ `cdp` — `-i` interface, `-p` passive listening, `-c` store captured CDP packets.
+ Many binaries built around Cisco-specific L2/L3 protocols (CDP, HSRP, IGRP, RIP, IRDP).
+ Use `ass` in passive/monitor mode (`-m`) first to map routing behaviour before any active probing.

## Notes

- Install (Kali): `apt install irpas` (preinstalled).
- Install (Arch): `yay -S irpas` (AUR) — no Distros PA generally; build from https://github.com/nonoo/irpas.
- Very old (2003) toolkit; needs tweaks (modern glibc/gcc fixes or run inside a Docker container).
- Use carefully — route injection tools can take entire networks offline; only run on internal authorized pentests.
- A cleaner modern equivalent for CDP sniffing in Kali is `cdpsnarf`; combine with exploit-db CVE lookups for the discovered Cisco devices.
- `cdp` modern equivalent in Kali = `cdpsnarf`; safer & nicer output.
