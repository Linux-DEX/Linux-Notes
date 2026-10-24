# Introduction
+ p0f is a passive OS fingerprinting tool — identifies remote systems without sending anything.
+ It reads TCP/IP header quirks (TTL, window size, MSS, options order) and matches them against a signature DB.
+ Zero traffic generated means it flies under IDS radar — true passive recon.
+ Can also spot firewall/NAT presence, uptime estimation, and distance (hops) to a host.

# Commands
1. **Fingerprint live traffic on an interface:**
```bash
$ sudo p0f -i eth0
```
+ Every new TCP connection gets classified in the console: OS, versions, precision, distance.

2. **Analyze a pcap file instead of live capture:**
```bash
$ sudo p0f -r capture.pcap
```
+ Handy for forensic triage of traffic you did not generate.

3. **Log all matches to a file and run in background:**
```bash
$ sudo p0f -i eth0 -o /tmp/p0f.log &
```

4. **Restrict analysis to a single host with a BPF filter:**
```bash
$ sudo p0f -i eth0 'host 10.10.10.5'
```

5. **Show less common/"full" signature details for each match:**
```bash
$ sudo p0f -i eth0 -u nobody -c
```
+ `-u` drops privileges after iface setup; `-c` enables certain compatibility modes.

6. **Read from a file of packets in libpcap format, using an alternate signature file:**
```bash
$ sudo p0f -r capture.pcap -s p0f.fp
```

## Options
+ `-i IFACE` — live sniffing interface.
+ `-r FILE` — read packets from a pcap dump instead of the wire.
+ `-o FILE` — append fingerprint results to a log file.
+ `-f FILE` — use a custom fingerprint signature database (default `p0f.fp`).
+ `-s SOCKET` — also serve results over a UNIX API socket for other tools to query.
+ `'BPF'` — a standard tcpdump-style capture filter as the trailing argument.

## Notes
+ Install on Kali: `apt install p0f` (signature file lives at `/etc/p0f/p0f.fp` or `/etc/p0f/`).
+ Arch: `pacman -S p0f` may package an older naming layout; check the AUR `yay -S p0f` if missing.
+ First contact from a host is best — packets after middleboxes/NAT rewrite are less reliable.
+ Combine with nmap's active OS detection to cross-verify passive guesses.
+ The signature DB is community-maintained; unknown OSes show as `???` — add your own sigs to `p0f.fp`.
