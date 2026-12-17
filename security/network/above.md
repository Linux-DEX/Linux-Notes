# Introduction

+ Above is a passive network sniffer that finds weak protocols and insecure network devices.
+ It uses only network traffic. It sends no probes, so it makes no noise on the air.
+ The tool is built on Scapy and needs root to capture traffic.
+ It detects up to 24 protocols, for example STP, CDP, LLDP, DTP, VLAN (802.1Q), OSPF, EIGRP, VRRP, HSRP, GLBP, LLMNR, NBT-NS, mDNS, DHCP, SSDP, MNDP, and SNMP.
+ For each protocol it shows the attack impact, the tools that can abuse it, the addresses, technical values, and a mitigation.
+ Use it only on a network that you own, or that you have written permission to test.

# How it works

+ **Hot mode**: Above listens on an interface for a set time.
+ **Cold mode**: Above reads an existing `.pcap` file and does not touch the network.
+ Repeated detections are printed once. The `--output` pcap file still receives every captured frame.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install above
```

2. **Show the help:**
```bash
$ above -h
```

3. **Sniff on an interface for 120 seconds:**
```bash
$ sudo above --interface eth0 --timer 120
```
+ Stop the capture with `Ctrl+C`.

4. **Save the captured traffic to a pcap file:**
```bash
$ sudo above --interface eth0 --timer 120 --output above.pcap
```

5. **Analyze an existing pcap file (cold mode):**
```bash
$ sudo above --input capture.pcap
```

6. **Find hosts with passive ARP:**
```bash
$ sudo above --interface eth0 --timer 60 --passive-arp
```

7. **Search for VLAN IDs in the traffic:**
```bash
$ sudo above --interface eth0 --timer 120 --search-vlan
```
+ The result is printed as a table and written to `above_discovered_vlan.txt`.

## Options

+ `--interface <iface>` — the interface to listen on.
+ `--timer <seconds>` — how long to capture. Without a timer, capture runs until `Ctrl+C`.
+ `--output <file.pcap>` — write the captured frames to a pcap file.
+ `--input <file.pcap>` — read a pcap file instead of the interface.
+ `--passive-arp` — discover hosts from ARP traffic only.
+ `--search-vlan` — collect VLAN IDs seen in the traffic.

## Notes

+ Kali: `sudo apt install above`.
+ Other Linux: install with `pipx` from the upstream repository. Above needs Python 3.11 or later.
+ Arch: Above is not in the official repositories. Use `pipx` from the upstream repository, or check the AUR.
+ Without a timer or an input file, hot mode runs until you stop it.
+ The output shows the protocol, the risk, a tool that can abuse the protocol, and a mitigation. Use it as a checklist for the network owner.
