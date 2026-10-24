# Introduction
+ blueranger is a Linux-based tool that estimates the distance between you and a Bluetooth device by repeatedly pinging it and measuring signal strength (RSSI).
+ Useful for locating a target device within a room or for demonstrating how easy it is to find someone via a discoverable Bluetooth device.
+ Uses an inquiry loop of packets and produces a signal-strength estimate that roughly maps to distance.

# Commands
1. **Range a target device:**
```bash
$ blueranger hci0 00:11:22:33:44:55
```
+ Arguments: the Bluetooth interface, then the target's MAC address.

2. **Typical workflow:**
```bash
$ hcitool scan
$ blueranger hci0 00:11:22:33:44:55
```
+ First find the MAC with hcitool scan, then feed it to blueranger and watch signal strength go up as you get closer.

## Options
+ *-i*   : Bluetooth interface to transmit inquiries on (e.g. hci0)
+ *target MAC* : the address of the device you want to localize

# Notes
+ On Kali: `apt install blueranger`.
+ On Arch: install via AUR (often bundled with the bluesnarfer/bluelog scripts).
+ Distance estimates are very rough — walls, phone orientation and adapter gain skew RSSI; use it as a "warmer/colder" finder.
+ Requires a Bluetooth adapter that can report RSSI, most Broadcom/CSR dongles do; cheap knockoffs sometimes don't.
+ Remember the target must be discoverable; on non-discoverable targets you need Ubertooth or a fingerprinted BD_ADDR.
+ Fun party trick: it only reads signal strength, so nothing is sent to the phone itself — pure passive ranging.
