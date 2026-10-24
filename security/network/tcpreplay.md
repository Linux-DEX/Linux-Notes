# Introduction

- **tcpreplay** re-sends (replays) previously captured `.pcap` traffic on a raw network interface — packet-for-packet, byte-for-byte.
- Perfect for **traffic generation** in lab testing, IDS/IPS verification, and reproducing exploit traffic without a live attacker.
- Writes raw L2/L3 frames directly to a NIC — requires real (or veth/tap) interfaces, so you'll often run as root.
- Companion tools from the same suite: `tcpprep` (bidirectional flow-splitting), `tcprewrite` (rewrite IPs/MACs/ports).

# Commands

1. **Replay a capture file at full speed:**
```bash
$ sudo tcpreplay -i eth0 -t capture.pcap
```
+ `-i` interface, `-t` top speed (ignore original packet timing).

2. **Replay at original captured timing:**
```bash
$ sudo tcpreplay -i eth0 capture.pcap
```

3. **Multi-interface replay with bidirectional splitting (primary use case):**
```bash
$ tcpprep --auto=router -i capture.pcap -o cache.idx
$ sudo tcpreplay -i eth0 -j eth1 --cachefile cache.idx -t capture.pcap
```

4. **Replay at a fixed rate (packets per second):**
```bash
$ sudo tcpreplay -i eth0 --pps 1000 capture.pcap
```

5. **Replay endlessly between two NICs for baseline testing:**
```bash
$ sudo tcpreplay -i eth0 -i eth1 --loop 0 capture.pcap
```

## Options

+ `-i IFACE` — primary output interface.
+ `-j IFACE` — secondary interface (after `tcpprep` split).
+ `-t` — maximum speed / no delay; `--pps N` and `--mbps N` fixed-rate modes.
+ `--cachefile` — per-side flow cache produced by `tcpprep`.
+ `--loop N` — replay N times (0 = infinite).
+ `-l` — list all packets in file; `--stats N` keep stats output.

## Notes

- Install (Kali): `apt install tcpreplay` (preinstalled).
- Install (Arch): `pacman -S tcpreplay` (community repo).
- Never replay toward production — it will look like an L2 flood or BGP route-table bomb.
- Use `tcprewrite` to rewrite IPs/MACs before replaying into an isolated test environment.
- If set to `--listen`, can also act as a passive traffic sink for IPS testing (`--listen` mode).
- Towards an IDS, combine with Suricata/Zeek to test detection rules end-to-end.
