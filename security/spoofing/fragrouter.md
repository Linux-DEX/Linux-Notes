# Introduction
+ fragrouter fragments network traffic in an unusual order/shape to slip past Network IDS (NIDS).
+ It is a one-way router: it forwards what it receives, after deliberately confusing fragmentation patterns.
+ Classic companion to arp-spoofing attacks: poison the victim, then fragrouter their flows through you.
+ From the old Dug Song/Wu-ftpd era — an educational demonstration of why NIDS need fragment reassembly.

# Commands
1. **Run fragrouter on an interface in a chosen evasion mode (e.g. `-e3`):**
```bash
$ sudo fragrouter -e3 -i eth0
```
+ `-e3` is one of the classic "deconfusion" modes; different `-e` modes use different fragmentation tricks.

2. **Set up MITM before/with fragrouter (funnel victim traffic through you):**
```bash
$ sudo sysctl -w net.ipv4.ip_forward=1
$ sudo arpspoof -i eth0 -t 192.168.1.50 192.168.1.1 &
$ sudo fragrouter -i eth0
```
+ With mode 1 (default) traffic is forwarded with no special obfuscation — useful baseline.

3. **Test NIDS evasion with a specific fragmentation mode (classic modes: -B1, -F1, -F2, -F3 etc.):**
```bash
$ sudo fragrouter -B1 -i eth0
```
+ Each mode letter+digit is a documented evasion technique (see the man page for the list).

4. **Verify forwarded traffic with tcpdump in another window:**
```bash
$ sudo tcpdump -i eth0 -nn 'host 192.168.1.50'
```

## Options
+ `-i IFACE` — interface on which to forward/evasively send.
+ `-eN` — a specific documented evasion mode (deprecated wait tests etc.).
+ `-B1` — the most classic "basic insertion" mode; `-F1`/`-F2`/`-F3`/... — fragmentation schemes.
+ `-w` — wait for full interface recognition; `-h` — help.

## Notes
+ Install on Kali: usually present as `apt install fragrouter` (check `apt search fragrouter` — some streamlines drop it).
+ Arch: not packaged — build from old source, or `yay -S fragrouter` if an AUR copy survives.
+ Turns on IP forwarding implicitly in its own way; run `sysctl net.ipv4.ip_forward=1` for consistent behavior.
+ The tool's modes confuse NIDS but not the network itself — the destination host reassembles; end hosts get correct data.
+ Combine with tools like snort IDS in the lab to prove evasion works, then document why NIDS need reassembly in streaming mode.
