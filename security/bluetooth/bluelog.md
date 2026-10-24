# Introduction
+ bluelog is a Bluetooth site survey tool (Linux) that finds and logs all discoverable Bluetooth devices nearby.
+ Designed for wardriving: writes a simple log file of device MAC, name, and timestamp for every discoverable device it hears.
+ Supports continuous scanning, device counts and even known-device highlighting during conferences or vehicle surveys.

# Commands
1. **Scan with the default hci0 adapter and log to a file:**
```bash
$ bluelog -i hci0 -o bluescan.log
```
+ Runs until stopped with Ctrl-C; the log file grows as devices are found.

2. **Verbose scan, showing detected names live:**
```bash
$ bluelog -i hci0 -v -c
```
+ `-v` prints live device info, `-c` shows the running count of found devices.

## Options
+ *-i*   : Bluetooth interface/adapter to use (default hci0)
+ *-o*   : output file to append the survey results to
+ *-v*   : verbose, live report of each discovery
+ *-c*   : show the device count as you scan
+ *-N*   : don't do name lookups (faster, MAC-only)
+ *-q*   : quiet mode, only the log file is updated

# Notes
+ On Kali: `apt install bluelog`.
+ On Arch: install via AUR.
+ BlueZ's `hciconfig hci0 up` before scanning — a down adapter sees nothing.
+ Only devices set to discoverable will be found; hidden (non-pairable/discoverable-off) ones need an Ubertooth to hear.
+ For a live interactive scanner see `btscanner`; bluelog is the more fire-and-forget logging option.
