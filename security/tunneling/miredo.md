# Introduction

+ miredo is a Teredo IPv6 tunnel client: gives you an IPv6 address (2001:0::/32 range) even behind NAT by tunneling IPv6 in UDP/IPv4 NAT-traversal fashion.
+ Useful when you only have IPv4 + NAT and want to test IPv6 endpoints or reach an IPv6-only lab/CTF network.
+ It is a standard, standards-tracked (Teredo, RFC 4380) tunnel: the system creates a `teredo` interface; no server-side control needed (uses public Teredo relays).
+ Very much a convenience tool — not a pentest-privacy tunnel; treat it like "IPv6 over UDP".

# Commands

1. **Install and start the service:**
```bash
$ sudo apt install miredo
$ sudo systemctl start miredo
```
+ Creates the `teredo` interface and requests an IPv6 tunnel address.

2. **Check you actually have a Teredo address:**
```bash
$ ip -6 addr show dev teredo
```

3. **Verify IPv6 connectivity through the tunnel:**
```bash
$ ping6 -c3 ipv6.google.com
```

4. **Restart with a different Teredo server if the default is flaky:**
```bash
$ sudo systemctl stop miredo
$ sudo sed -i 's/^# ServerAddress.*/ServerAddress teredo.remlab.net/' /etc/miredo.conf
$ sudo systemctl start miredo
```

## Options

+ `ServerAddress` (in /etc/miredo.conf) — the Teredo server used for address allocation.
+ `InterfaceTunnel` — the interface name (default `teredo`).
+ Run as a systemd service after install (Kali/Debian) — usually zero-configuration.

## Notes

+ Kali: `apt install miredo`; Arch: `pacman -S miredo` (service: `systemctl start miredo`).
+ Many public Teredo relays are being decommissioned — result can be one-way (server works, replies don't); test another server if stuck.
+ If your host already has IPv6 (RA, DHCPv6), miredo is unnecessary and may cause route conflicts — check `ip -6 route` first.
+ Security-wise, Teredo punches through NAT and can expose your IPv6 stack to remote scanners — harden the firewall (`ufs`/iptables input) for the teredo interface.
+ For pentesting IPv6-target-only lab machines, miredo is a quick shortcut to having an IPv6 source address.
