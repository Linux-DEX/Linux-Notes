# Introduction
+ macchanger (GNU MAC Changer) lets you view and spoof the MAC address of your network interfaces.
+ Useful for wireless auditing (avoid leaving a real hardware MAC in logs), bypassing MAC-based access rules, and testing DHCP / arpwatch setups.
+ Works per-interface, with random, same-vendor or known MACs, and supports OUI (vendor) lookups.

## Basic Syntax
```bash
$ macchanger [options] <interface>
```

## Commands
1. **Help command for macchanger:**
```bash
$ macchanger --help
```

2. **Show the current MAC address of an interface:**
```bash
$ macchanger -s wlan0
```

3. **Change the MAC to a fully random one:**
```bash
$ sudo ip link set dev wlan0 down
$ sudo macchanger -r wlan0
$ sudo ip link set dev wlan0 up
```

4. **Keep the same vendor (only last 3 bytes random):**
```bash
$ sudo ip link set dev wlan0 down
$ sudo macchanger -e wlan0
$ sudo ip link set dev wlan0 up
```

5. **Set a specific MAC address:**
```bash
$ sudo ip link set dev eth0 down
$ sudo macchanger --mac=AA:BB:CC:DD:EE:FF eth0
$ sudo ip link set dev eth0 up
```

6. **Print a list of known vendors and exit:**
```bash
$ macchanger -l | grep -i apple
```

7. **Restore the burned-in (permanent) MAC address:**
```bash
$ sudo macchanger -p wlan0
```

## Options
| Option | Effect |
| ------ | ------ |
| -s | show current, permanent MAC |
| -e | randomize only device bytes (keep vendor) |
| -a | randomize only device bytes, same kind |
| -A | randomize vendor + device |
| -r | fully random MAC |
| -l | list known vendors |
| -p | reset to permanent hardware MAC |
| -m, --mac=XX | set custom MAC |

## Notes
+ The interface must be down while changing the MAC; NetworkManager changes it back on reconnect — downgrade no problem with `nmcli connection modify <name> 802-3-ethernet.cloned-mac-address random`.
+ `ip a` after the change confirms the new address.
+ On Arch install `macchanger` from pacman.
