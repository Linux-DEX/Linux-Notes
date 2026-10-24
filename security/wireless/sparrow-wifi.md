# Introduction
+ sparrow-wifi is a modern GUI and command-line WiFi analyzer that covers both 2.4 GHz and 5 GHz channels.
+ Adds Bluetooth scanning (device discovery with RSSI) and SDR spectrum analysis (via HackRF or RTL-SDR) inside the same interface.
+ Can also run remote campaigns through a built-in agent over HTTP, useful for headless Raspberry Pi rigs.

# Commands
1. **Launch the GUI (needs a display):**
```bash
$ sudo sparrow-wifi
```
+ Root lets it switch channels and do active scans.

2. **Run the remote agent (headless scanning server):**
```bash
$ sudo sparrow-wifi  --agent
```
+ Point the GUI (or a browser) at http://<host>:8080 to see networks, Bluetooth devices and the spectrum.

3. **Save a spectrum plot / export current data:**
```bash
$ sudo sparrow-wifi --export ./data.csv
```

## Options
+ *--agent*   : run the remote agent mode for remote/headless operation
+ *-b*        : enable bluetooth scanning tab
+ *-s*        : SDR spectrum-analysis view (HackRF / rtl-sdr hardware)
+ *--csv*     : CSV output mode for scripted capture

# Notes
+ On Kali: `apt install sparrow-wifi` may be missing — install it via its git repo with `python3` + PyQt5 plus `git clone https://github.com/ghostop14/sparrow-wifi` and run `sudo ./sparrowwifiagent`/`sudo ./sparrow-wifi`.
+ On Arch: `yay -S sparrow-wifi` (AUR).
+ It needs a separate SDR device (HackRF One or an RTL-SDR dongle) for the spectrum-analysis tab, and a Bluetooth adapter (`hci0`) for the Bluetooth tab.
+ Useful when kismet is overkill: it gives a clean live view plus per-channel graphs rather than a full IDS pipeline.
+ Bluetooth scan shows MAC, RSSI and names; a directional hackrf can roughly triangulate device positions.
