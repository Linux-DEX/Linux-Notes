# Introduction

+ voiphopper is a Voice VLAN (VVoIP) hopper — it discovers and authenticates onto the voice VLAN from a data port.
+ Emulates IP phone behaviors: LLDP-MED / CDP discovery, DHCP option 176/242 config parsing, 802.1X EAP-MD5 attempts.
+ Lets a pentest laptop inherit voice VLAN privileges to reach SIP/Cisco phones and PBXes otherwise isolated.
+ Supports many vendors: Cisco, Avaya, Nortel, Foundry/Brocade, Extreme, Nortel, and generic LLDP-MED.

# Commands

1. **Attempt to hop onto the voice VLAN with automatic discovery:**
```bash
$ sudo voiphopper -i eth0 -d -v 2
```

2. **Force Cisco CDP-based discovery:**
```bash
$ sudo voiphopper -i eth0 -c -v 2
```

3. **Force LLDP-MED based discovery:**
```bash
$ sudo voiphopper -i eth0 -z -v 2
```

4. **Use a specific VoIP brand fingerprint:**
```bash
$ sudo voiphopper -s avaya -i eth0 -v 2
```

5. **Attempt EAP-MD5 802.1X authentication:**
```bash
$ sudo voiphopper -i eth0 -l -u user -p pass
```

## Options

+ `-i eth0` — interface to use.
+ `-d` — dynamic voice VLAN discovery (auto).
+ `-v 2` — verbosity level.
+ `-c` — Cisco CDP spoof mode.
+ `-z` — LLDP-MED mode.
+ `-s brand` — vendor fingerprint (cisco, avaya, nortel, etc.).
+ `-l` — attempt 802.1X EAP-MD5 auth.
+ `-m MAC` — spoof a specific source MAC.

## Notes

+ Requires root and a wired port; wireless won't see LLDP/CDP.
+ Success shows the learned voice VLAN tag, DHCP address in voice subnet, and a new route table.
+ On Kali: `apt install voiphopper`.
+ On Arch: `yay -S voiphopper` (AUR).
+ Test on a quarantine port first — some switches lock the port after CDP/LLDP violations.
+ Check `ip a` after running: the interface usually gets reconfigured in the voice VLAN.
