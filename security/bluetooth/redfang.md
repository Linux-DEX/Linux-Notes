# Introduction
+ redfang (usually installed as the `fang` command) finds non-discoverable Bluetooth devices by brute-forcing the last bytes of their BD_ADDR.
+ It pings successive addresses, then uses RSSI (combined with expected path loss) to identify the device closest to you — the target.
+ Useful once you know a device is nearby but cannot find it in normal scans.

# Commands
1. **Basic usage: hunt a device by partial BD_ADDR:**
```bash
$ fang 5 3 00:01:F10:00
```
+ Arguments: `<major> <minor> <addr-prefix>`; recheck the man page or script header, argument order saved here means (major, minor, prefix).

2. **Probe with a specific Bluetooth adapter:**
```bash
$ fang -i hci0 5 3 00:01:F10
```
+ The tool generates candidate addresses that fill in your prefix plus brute-forced last bytes, then pings each one.

## Options
+ *-i*      : Bluetooth adapter (hciX) to use for inquiries
+ *major*   : rough number of address bytes to try in the outer loop
+ *minor*   : round of bubble-search refinement (how close RSSI pings get)
+ *prefix*  : the known leading bytes of the target's BD_ADDR

# Notes
+ On Kali: `apt install redfang`.
+ On Arch: install via AUR.
+ Speed depends entirely on how many unknown bytes you have left — a 24-bit prefix leaves ~16M candidates, so do not give it nothing.
+ Works best with a highly-directional or high-gain adapter so you walk toward the target while RSSI grows.
+ Complementary to blueranger — fang *finds* a hidden MAC, blueranger *ranges* a known MAC.
