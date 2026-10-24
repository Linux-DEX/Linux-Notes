# Introduction
+ Ubertooth One is open-source Bluetooth/BLE sniffer hardware; in Kali/Arch you interact with it through the `ubertooth-*` command-line tools.
+ `ubertooth-btle` sniffs Bluetooth Low Energy (BLE) advertising packets, connection setup and ongoing traffic — even from non-discoverable devices.
+ `ubertooth-util` reports firmware/hardware status and can set tuning, modulation and other device parameters.

# Commands
1. **Sniff BLE to a pcap file for Wireshark:**
```bash
$ ubertooth-btle -f -c output.pcap
```
+ `-f` follows connections, `-c` writes a pcap you can open in Wireshark with the nRF Sniffer / BTLE dissector.

2. **Check the firmware and hardware status:**
```bash
$ ubertooth-util -i
```
+ Prints firmware version, serial number and per-module status; verify the board is working before everything else.

3. **Target a specific BLE access address:**
```bash
$ ubertooth-btle -f -a 0x9A0B2245 -c traffic.pcap
```
+ `-a` filters on a specific connection's access address so you only log the one connection you care about.

## Options
+ *ubertooth-btle -f*   : follow (sniff connections, not just advertisements)
+ *ubertooth-btle -c*   : write a .pcap capture file
+ *ubertooth-btle -a*   : connect to a specific access address (hex)
+ *ubertooth-btle -m*   : mobile connections mode / flag
+ *ubertooth-util -i*   : reports the firmware, serial and status info

# Notes
+ On Kali: `apt install ubertooth`.
+ On Arch: `pacman -S ubertooth` (community pkg), or `yay -S ubertooth` if the pkg is stale.
+ Requires the physical Ubertooth One USB dongle; no software mode exists for full BLE sniffing.
+ Flash firmware with `ubertooth-dfu -d bluetooth_rxtx.dfu -r` and update via `ubertooth-rf`.
+ Pair the captures with Wireshark (set the BTLE link-layer type) — you get full L2CAP/L2CAP-level dissection for free.
