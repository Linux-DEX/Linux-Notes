# Introduction

- **arping** sends ARP requests across the local network segment instead of ICMP — perfect to reach hosts that block ICMP.
- It operates only on Layer 2, so it cannot cross routers — great for direct-lan wardialing and device counting.
- Powerful for **detecting duplicate IPs** (e.g., a rogue DHCP server or attacker's machine claiming an existing IP).

# Commands

1. **ARP-ping a single host on a chosen interface:**
```bash
$ sudo arping -I eth0 192.168.1.1
```

2. **Detect duplicate IP assignments on the LAN:**
```bash
$ sudo arping -d -I eth0 192.168.1.10
```
+ `-d` reports duplicates found on the network (e.g., exactly two MACs answer).

3. **Count hosts and stop after 3 replies:**
```bash
$ sudo arping -c 3 -I eth0 192.168.1.1
```

4. **Sweep the entire subnet (loop with wrapping):**
```bash
$ for ip in $(seq 1 254); do arping -I eth0 -c 1 192.168.1.$ip 2>/dev/null | grep -q Reply && echo "Host: 192.168.1.$ip"; done
```
+ Better for large sweeps: use `arp-scan --localnet` or `fping` instead.

5. **Track whether the MAC ever changes — MITM detection:**
```bash
$ watch -n 1 "arping -I eth0 -c 1 router.ip"
```

## Options

+ `-I IFACE` — outgoing interface (required when multiple NICs).
+ `-c N` — number of packets to send.
+ `-d` — duplicate address detection mode (report >1 MAC per IP).
+ `-f` — exit after first reply.
+ `-U` — unsolicited ARP mode / grattuitously ARP the network.
+ `-w N` — total timeout seconds.

## Notes

- Install (Kali): `apt install arping` (usually preinstalled — iputils-arping on some distros).
- Install (Arch): `pacman -S iputils` (ships `arping`).
- Requires `sudo` (raw ARP) unless run with the `cap_net_raw` capability.
- No help beyond routers: ARP is link-local only; use ICMP ping for distant hosts.
- If ARP replies come from two different MACs → gateway spoofing / IP conflict / MITM in progress.
- `arp-scan` (same author ecosystem) extends this idea to full subnet enumeration.
