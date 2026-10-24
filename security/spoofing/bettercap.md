# Introduction
+ Bettercap is a powerful, modular man-in-the-middle (MITM) framework — the Swiss army knife for network attacks and monitoring.
+ It can spoof ARP/DNS, sniff traffic and credentials, harvest WiFi probes, act as an HTTP/HTTPS proxy (with SSL stripping or hsts bypass), do WiFi / BLE / HID attacks, and even serve its own web UI.
+ It replaced the older Ettercap / dsniff workflow in Kali — interactive, scriptable with `.cap` scripts, and module based.

## Basic Syntax
```bash
$ sudo bettercap -iface <interface>
```

## Commands
1. **Help / module list inside the interactive session:**
```bash
$ sudo bettercap -iface wlan0
>> help
```

2. **Discover hosts on the current network:**
```bash
>> net.probe on
>> net.show
```

3. **ARP spoofing MITM against the whole LAN:**
```bash
>> set arp.spoof.targets 192.168.1.1
>> arp.spoof on
```

- then check `net.sniff on` to see intercepted traffic.

4. **Sniff passwords / credentials:**
```bash
>> net.sniff on
>> set net.sniff.local true
```

5. **DNS spoofing every host to our IP:**
```bash
>> set dns.spoof.all true
>> set dns.spoof.domains *.example.com
>> dns.spoof on
```

6. **HTTPs downgrade with the transparent HTTP proxy:**
```bash
>> set http.proxy.sslstrip true
>> http.proxy on
```

7. **WiFi module — recon and deauth:**
```bash
>> set wifi.interface wlan0
>> wifi.recon on
>> wifi.deauth <target BSSID>
```

8. **Run everything from a `.cap` script:**
```bash
$ sudo bettercap -iface eth0 -caplet /usr/share/bettercap/caplets/arp-spoof.cap
```

## Modules
| Module | Purpose |
| ------ | ------- |
| net.probe / net.show | host discovery and listing |
| arp.spoof | ARP cache poisoning (MITM) |
| dns.spoof | DNS responses spoofing |
| net.sniff | traffic and credential sniffing |
| http.proxy | HTTP(S) proxy, sslstrip |
| wifi.* | WiFi recon, deauth, handshake capture |

## Notes
+ Requires root; on Arch install `bettercap` (pacman) or from source for latest caplets (`sudo bettercap -update` builds caplets).
+ Only attack networks you own or are authorized to test.
