# Introduction

- **masscan** claims to be "the fastest port scanner in the world" — can send millions of packets per second with a custom userland TCP/IP stack.
- Designed to scan the entire Internet in minutes; on a LAN, use reduced `--rate` to avoid overwhelming switches/routers.
- Output supports many formats: `--output-format` (xml, json, greppable, list, binary) — similar flags to nmap for pipeline use.
- WARNING: no payload inspection — it only tells you the port is open, not the service version.

# Commands

1. **Simple full /8 scan of port 80 and 443:**
```bash
$ sudo masscan 10.0.0.0/8 -p80,443 --rate 100000
```

2. **Save as greppable (nmap-compat) output:**
```bash
$ sudo masscan 10.0.0.0/8 -p1-65535 --rate 10000 --banners -oG out.gnmap
```

3. **With banners (grabs are slow but informative):**
```bash
$ sudo masscan 10.0.0.0/8 -p80 --rate 50000 --banners
```

4. **Exclude yourself/infrastructure from scanning:**
```bash
$ sudo masscan 192.168.0.0/16 -p22 -e eth0 --exclude 192.168.1.1
```

## Options

+ `-p` — TCP/UDP ports (`-p80`, `-p1-65535`, `-p80,443`).
+ `--rate N` — packets-per-second target.
+ `-e IFACE` — interface to scan from (raw mode).
+ `--banners` — grab HTTP headers, TLS certs, SSH banners, etc.
+ `--exclude IP` — exclude hosts from the target range.
+ `-oG` / `-oX` / `-oJ` / `-oL` — nmap-greppable, XML, JSON, list output.

## Notes

- Install (Kali): `apt install masscan` (preinstalled).
- Install (Arch): `pacman -S masscan` (community repo) or build from https://github.com/robertdavidgraham/masscan.
- **Firewall conflict**: masscan must be the only raw-traffic tool running; it often conflicts with iptables or other packet tools. Rule of thumb: `sudo iptables -F` or at least accept SYN packets, or run from a clean VM.
- Rates >100k pps on home Wi-Fi will melt your router; ~10k pps is a good LAN ceiling.
- It uses a raw socket directly — ports you scan may be refused by local firewalls; use `--wait` (1s) if behind NAT.
- Works only for TCP-connect-style confirmation; follow up with nmap for version details.
