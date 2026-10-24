# Introduction
+ wifi-honey creates multiple rogue access points (a "honeypot" swarm) all broadcasting the same SSID to lure WiFi clients.
+ Classic tool for man-in-the-middle attacks: confused clients associate with the fake AP, and the host then bridges/intercepts their traffic.
+ Sets up multiple virtual hostapd APs on one adapter and handles the under-the-hood juggling so clients stay confused about which AP is real.

# Commands
1. **Create a honeypot swarm on a channel:**
```bash
$ sudo wifi-honey MyHomeNet wlan0 11
```
+ Arguments order: ESSID, wireless interface, channel.

2. **Typical follow-up to actually intercept traffic:**
```bash
$ sudo wifi-honey MyHomeNet wlan0 11
$ sudo tcpdump -i wlan1 -w honeypot.pcap
```
+ Once clients connect, sniff the traffic on an additional interface or bridge it out to the internet through a vpn/ipfwd.

## Options
+ The tool takes only 3 positional arguments:
+ *ESSID*       : the network name to imitate
+ *interface*   : the physical wireless adapter to use
+ *channel*     : the channel to broadcast on (1-14)

# Notes
+ On Kali: `apt install wifi-honey`.
+ On Arch: install via AUR, or grab the script from the original author's site.
+ Uses hostapd internally, so make sure hostapd and airtun-ng / bridge utilities are installed too.
+ It spawns multiple APs (the "honey" part) specifically to confuse clients that prefer to join a BSS of that ESSID with the strongest signal.
+ Use only on networks you own — broadcasting someone else's SSID in public is an evil-twin attack and generally illegal.
