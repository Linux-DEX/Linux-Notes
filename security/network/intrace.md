# Introduction

- **intrace** performs an internal traceroute by exploiting an already-established TCP session — the same trick as 0trace but newer/easier.
- It reuses live connections (SSH, HTTPS, SMTP, DNS...) so it can trace **behind firewalls** which only permit established traffic.
- Gives the same "how many hops does my connection really traverse" info on port 80/443 that a blocked ICMP traceroute can't.
- Note: must be pointed at a port open and actively reachable — with a truly-running remote server.

# Commands

1. **Trace inside an existing HTTPS session:**
```bash
$ intrace -h target.com -p 443
```
+ `-h` host, `-p` port — establishes a connection and piggybacks on it.

2. **Trace inside an SSH connection (port 22):**
```bash
$ intrace -h target.com -p 22
```

3. **Set the probe source port/packet count:**
```bash
$ intrace -h target.com -p 443 -n 20
```

4. **Compare with classic ICMP path:**
```bash
$ traceroute target.com
```

## Options

+ `-h HOST` — target hostname or IP.
+ `-p PORT` — TCP port to connect to (default 80).
+ `-n COUNT` — number of probe packets per hop.
+ `-t SECONDS` — per-hop timeout.
+ `-d` — enable debug output showing raw packets.
+ `-i IFACE` — bind to a specific interface.

## Notes

- Install (Kali): `apt install intrace` (preinstalled).
- Install (Arch): `yay -S intrace` (AUR) or build from https://github.com/r00t-3xp10it/intrace.
- Needs root (raw packets / TTL modification of TCP probe).
- Requires the target to accept real TCP connections — try 25, 80, 443, 22.
- Usual limitation: infrastructure with TTL-inspection won't reveal inner path — accept partial results.
- Prefer intrace to 0trace today: actively maintained, cleaner usage and output.
