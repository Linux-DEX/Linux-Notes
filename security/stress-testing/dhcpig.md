# Introduction

+ dhcpig is a DHCP exhaustion / DoS tool and scanner written in Python (scapy-based).
+ Requests and releases massive numbers of DHCP leases from every interface, starving the DHCP pool.
+ Includes supporting modules to scan rogue DHCP broadcasts and detect legitimate servers on a LAN.
+ Useful to demonstrate how easily a flat LAN can be pinned by a single misbehaving host.

# Commands

1. **Exhaust the DHCP pool on an interface:**
```bash
$ sudo dhcpig eth0
```
+ Repeatedly sends DISCOVER/REQUEST/RELEASE to drain available leases.

2. **Exhaust with concurrent listeners:**
```bash
$ sudo dhcpig -v eth0 --limit 1000
```

3. **Scan for rogue/improper DHCP broadcasts:**
```bash
$ sudo dhcpig --scan eth0
```

4. **Use an alternate MAC per request (spoofing):**
```bash
$ sudo dhcpig -m eth0
```

## Options

+ `-v` — verbose output.
+ `--limit N` — stop after N leases requested.
+ `--scan` — passive scan mode, detect DHCP servers/rogues.
+ `-m` — use spoofed/random MACs for each lease attempt.
+ `-h` — usage/help.

## Notes

+ Fires at the DHCP server until the pool runs dry — expect the whole VLAN to lose address assignment.
+ Mitigation: DHCP snooping + lease limiting at the switch, or rate-limited DHCP relay.
+ On Kali: `apt install dhcpig`.
+ On Arch: `yay -S dhcpig` (AUR).
+ Requires root — uses raw scapy sockets.
+ Combo: run `--scan` first to identify the DHCP server(s) before the exhaustion run.
