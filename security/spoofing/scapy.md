# Introduction
+ scapy is a powerful Python library (and interactive shell) for crafting, sending, sniffing, and dissecting packets.
+ Build any packet from raw layers — Ethernet, IP, TCP, ARP, DNS — and send it yourself.
+ Ideal for custom attacks, protocol research, and fuzzing; the bundled `scapy` REPL gives rich `ls()`/`help()` introspection.

# Commands
1. **Start an interactive scapy session:**
```bash
$ sudo scapy
```
+ Inside the shell you can build, send, sniff, and dissect packets in real time.

2. **Quick host discovery with an ARP ping over a subnet:**
```bash
>>> ans, unans = srp(Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst="192.168.1.0/24"), timeout=2)
>>> ans.summary()
```
+ `srp` sends at Layer 2 and waits for responses; `ans.summary()` prints who answered.

3. **TCP SYN scan a handful of ports (half-open scan):**
```bash
>>> conf.verb = 0
>>> ans, unans = sr(IP(dst="10.10.10.5")/TCP(flags="S", dport=[22, 80, 443, 8080]), timeout=2)
>>> for s, r in ans:
...     if r[TCP].flags == 0x12: print(s[TCP].dport, "OPEN")
```
+ flags `0x12` = SYN+ACK (open); `0x14` = RST (closed).

4. **Sniff live packets, write them to a pcap, and read the capture back:**
```bash
>>> sniff(filter="arp", iface="eth0", count=10, prn=lambda p: p.summary())
>>> wrpcap("out.pcap", sniff(iface="eth0", count=50))
>>> rdpcap("out.pcap")
```
+ Supports `filter=` BPF expressions, `iface=`, and `prn=` callbacks per packet.

5. **Craft, send, and dissect custom traffic:**
```bash
>>> send(IP(dst="10.10.10.5")/TCP(dport=80, flags="S"))
>>> ans = sr1(IP(dst="8.8.8.8")/UDP(dport=53)/DNS(rd=1, qd=DNSQR(qname="example.com")))
>>> ans[DNS].an.summary()
```
+ `send()` injects at Layer 3; `sr1()` sends one packet and returns its first reply.

## Options
+ `sr()` / `sr1()` / `srp()` — send packets (first reply / at L2); `send()`/`sendp()` — inject at L3/L2.
+ `sniff()` — capture live packets; supports `filter=` BPF, `iface=`, `prn=` callback.
+ `ls(IP)` — show field names and defaults for a layer; great for learning protocol details.

## Notes
+ Run as root — `sudo scapy` — most raw-socket operations need privileges.
+ Install on Kali: `apt install scapy` or `apt install python3-scapy`; bleeding edge via `pip3 install scapy`, Arch: `pacman -S scapy` / `yay -S scapy`.
+ Works from Python code too: `python3 -c "from scapy.all import *; print(IP(dst='1.1.1.1')/TCP(dport=443))"`.
+ `dir(Packet)` + `ls()` are your best friends — memorise them for fast field discovery.
+ OS fingerprinting and tricky checksums are done for you; scapy fixes fields automatically unless you lock them.
