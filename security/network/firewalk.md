# Introduction

- **firewalk** probes firewall/filter rules by sending packets with very specific/hard-coded TTLs to see if they pass through or get dropped.
- It reveals **an intermediate firewall's filtering attitude** — whether a port is "open to pass through" or explicitly denied.
- Historical tool (2002 re-discovered) — still educational for network layer ACLs.
- Best on ACL-bound networks where you can see how the first hops forward weird packets.

# Commands

1. **Basic firewalk run (sniffing via live interface):**
```bash
$ sudo firewalk -n -p TCP -i eth0 -t 1 target.com
```
+ `-n` disables DNS resolution, `-p TCP` sets the probe type, `-i` is the interface, `-t 1` starts the TTL at 1 (tune with `-b N` too).

2. **Specify the TTL right behind the gateway hop count:**
```bash
$ sudo firewalk -n -p TCP -i eth0 -t 1 -b 1,2,3 target.com
```
+ The `-b 1,2,3` boundary tells firewalk to step through gateway hops 1, 2 and 3, reporting where the probes stop.

3. **UDP-based probe (some older firewalls only forward UDP):**
```bash
$ sudo firewalk -n -p UDP -i eth0 -t 1 target.com
```

4. **Specify the gateway manually:**
```bash
$ sudo firewalk -n -d target.com -g gw-ip 80,443
```

## Options

+ `-n` — no DNS resolution (fast switch).
+ `-p` — protocol (TCP / UDP / ICMP) on which probes are sent.
+ `-i IFACE` — interface to sniff and send on.
+ `-t N` — initial TTL value; `-b N` — set the backoff TTL boundary (e.g. `-b 1,2,3` tests these gateways).
+ `-d HOST` — manual destination (skip auto-resolve).
+ `-g GW-IP` — manually set the gateway to firewalk through.

## Notes

- Install (Kali): `apt install firewalk` (or `apt install firewalk-tools`).
- Install (Arch): `yay -S firewalk` (AUR) — old source; check github.com/firewalk project.
- Only useful with **real control** over first few hops — requires raw socket / `sudo`.
- Tools like `hping3` can replicate with TTL flags (`-T 1`); manual tuning often preferred.
- `firewalk` output can be confusing; interpret "passive-drop" vs "rejected" carefully.
- Modern firewalls with DPI reject ALL probes regardless of TTL — results limited.
