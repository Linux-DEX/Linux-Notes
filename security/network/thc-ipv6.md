# Introduction

- **THC-IPV6** (a.k.a. the **atk6-* / "-"-style suite** — alive6, dnsdoctor6, fake_router6, etc.) is the de-facto IPv6 offensive toolkit by the THC/Hauser research group.
- It covers the usual tasks: host discovery (alive6), DNS-based probes (dnsdoctor6), sniffing, spoofing, sending-router-adverts fake_router6, DoS via RS flood, and more.
- Most commands in the suite are tiny shell/Perl/C scripts, so you generally call them by their tool name, not as one binary.
- IPv6 as a "forgotten layer" is a common pentest angle — many networks allow IPv6 without the scrutiny applied to IPv4.

# Commands

1. **Discover live IPv6 neighbours on a link:**
```bash
$ alive6 eth0
```
+ Sniffs RA/DNS/NDP traffic silently then sends probes.

2. **Send fake router advertisements (MITM/poison attack):**
```bash
$ sudo fake_router6 eth0
```
+ Targets rely on SLAAC — hosts may pick your fake gateway as default route.

3. **DNS zone/DNS server sanity probing:**
```bash
$ dnsdoctor6 dns.target.com
```

4. **Flood the network with router solicitation (DoS / path):**
```bash
$ sudo flood_router6 eth0
```

5. **Other key handy commands:**
```bash
$ dhcp6_remote eth0
```
+ Collects any DHCPv6 clients; `smurf6` performs IPv6 smurfing.

## Options

+_alive6: `-i IFACE`, `-r N` (number of requests), `-I ips.txt` (custom IP list).
+ fake_router6: `-s PREFIX/N` targeting specific prefix, `-c` send slacc config.
+ dnsdoctor6: `-t TYPE` (SOA / MX / NS), `-s NAMESERVER` target.
+ Most binaries accept `--help` — they were written standalone.
+ Parameter allergies: expect very few standardised flags across tools.

## Notes

- Install (Kali): `apt install thc-ipv6` (preinstalled — provides all atk6-* scripts).
- Install (Arch): `yay -S thc-ipv6` (AUR) — build instructions usually work out of the box.
- Requires a real (or raw) interface in promiscuous mode for active tools: `sudo ip link set eth0 promisc on`.
- IPv6 mitigations: RA guard on switches/port (802.1x) or DHCPv6-shield, else the toolkit just works.
- Docs are inline: individual binaries often have no man page; read `thc-ipv6-<tool>.txt` or `--help` in the source.
- Some distros still name them without `atk6-` prefix — try `alive6` and `atk6-alive6` to locate them.
