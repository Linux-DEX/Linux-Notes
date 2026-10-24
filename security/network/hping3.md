# Introduction
+ hping3 is a command-line oriented network packet crafting and analysis tool — like `ping` but with full control over header fields.
+ It can send custom TCP/UDP/ICMP/RAW-IP packets, firewall testing, idle scanning, port knocking, traceroute, DoS tests and MTU/fragmentation checks.
+ Often used for stress testing network equipment and testing firewall rules — it can build arbitrary packets on the fly.

## Basic Syntax
```bash
$ sudo hping3 [options] <target>
```

## Commands
1. **Help command for hping3:**
```bash
$ hping3 --help
```

2. **TCP SYN ping (check if a port is filtered/reachable):**
```bash
$ sudo hping3 -S -p 80 scanme.nmap.org
```

3. **Quick SYN flood stress test (lab only):**
```bash
$ sudo hping3 -S --flood -p 80 --rand-source 192.168.1.10
```

4. **UDP packet to a port:**
```bash
$ sudo hping3 -2 -p 53 8.8.8.8
```

- `-2` / `--udp` selects UDP mode.

5. **ICMP ping equivalent:**
```bash
$ sudo hping3 -1 192.168.1.1
```

6. **Set Custom packet parameters — spoofed source, TTL, window:**
```bash
$ sudo hping3 -S -p 80 -a 10.0.0.9 --ttl 64 --win 1024 scanme.nmap.org
```

7. **Traceroute over TCP port 443 (bypasses ICMP-only restrictions):**
```bash
$ sudo hping3 -S -p 443 --traceroute scanme.nmap.org
```

8. **Idle / zombie scanning (uses the idle host to scan indirectly):**
```bash
$ sudo hping3 -S -p 80 --idle <zombie-host> <target>
```

9. **Send packet data from a file (for firewall testing):**
```bash
$ sudo hping3 -S -p 80 -E payload.txt -d $(stat -c %s payload.txt) 192.168.1.1
```

## Common Options
| Option | Effect |
| ------ | ------ |
| -S, -A, -F, -U | set SYN / ACK / FIN / URG flags |
| -p <port> | destination port |
| -s <port> | source port |
| -a <IP> | spoof source IP |
| --flood | send packets as fast as possible |
| --rand-source | random source IP pool |
| -0 / -1 / -2 | RAW-IP / ICMP / UDP mode |
| -c <count> | send only N packets |
| -i u<sec> | packet interval in microseconds |

## Notes
+ Flood tests are for your own lab — never target anything you do not own.
+ Compare with `tcpdump` open on the receiver to inspect the crafted packets.
+ On Arch install `hping` from pacman / AUR; on Kali, `apt install hping3`.
