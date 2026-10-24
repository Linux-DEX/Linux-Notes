# Introduction

- **netmask** is a tiny CLI tool that converts between IP/netmask/CIDR/range notations and does network math.
- Useful for DFIR log work, ACL generation, or just resolving "give me the wildcard mask for 192.168.0.0/20".
- It can output wildcard masks, hex netmasks, expanded host lists, or router-friendly min/max addresses.

# Commands

1. **Print network info summary for a CIDR:**
```bash
$ netmask -s 192.168.1.0/24
```
+ `-s` standard notation `192.168.1.0/255.255.255.0`.

2. **Get a router-friendly wildcard mask (e.g., Cisco ACL):**
```bash
$ netmask 1.2.3.0/24
```

3. **Split a large network into subnets:**
```bash
$ netmask -c 10.0.0.0/16 -s
```
+ Chunk the range per usable host count (see `-c`/`-H` flags).

4. **Expand to a full list of host IPs:**
```bash
$ netmask -r 192.168.1.0/28
```
+ Prints a literal range of IPs `192.168.1.0-192.168.1.15`.

5. **Optimize a list of IPs into minimal supernet blocks:**
```bash
$ echo "192.168.0.10 192.168.0.11" | netmask -E
```

## Options

+ Default — cidr range to standard dotted-quad netmask.
+ `-s` — outputs `<net>/<dotted netmask>` ("standard/mask format").
+ `-r` — format as `<start>-<end>` range.
+ `-c N` — cut range into subnets of roughly N hosts each.
+ `-b` — output binary netmask; `-x` — hex netmask; `-w` — wildcard mask.
+ `-n` — suppress the leading network/netmask line.

## Notes

- Install (Kali): `apt install netmask` (preinstalled).
- Install (Arch): `pacman -S netmask` (community repo) — or `yay -S netmask` for AUR flavours.
- Great companion to `ipcalc` (GUI-ish version) for verifying user-provided networks.
- Watch out: many man pages/news call it `netmask`; some distros bundle as `libnetmask-*`.
- For lighter tasks, `python -c "import ipaddress; ..."`, `ipcalc`, or `whatmask` will do — netmask is just faster from CLI.
- Useful for generating Cisco/iptables deny lists: combine with `-w` flag to packetise.
