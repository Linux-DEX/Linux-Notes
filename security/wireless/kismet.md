# Introduction
+ Kismet is a passive, cross-platform wireless network detector, sniffer and intrusion detection system.
+ It works with WiFi (802.11), Bluetooth, SDR and more to discover networks, log packets, find hidden SSIDs and detect devices (even non-beacon / probe privacy — it watches for probe frames).
+ Separate from aircrack-ng — Kismet finds and logs, Aircrack-ng cracks.

## Basic Syntax
```bash
$ sudo kismet -c <capture-source>
```

## Commands
1. **Start Kismet with a specific wireless interface:**
```bash
$ sudo ip link set wlan0 down
$ sudo iw dev wlan0 set type monitor
$ sudo ip link set wlan0 up
$ sudo kismet -c wlan0
```

2. **Start Kismet and accept the terminal web UI:**
```bash
$ sudo kismet
```

- since 2016 Kismet runs a web server and the UI lives at `http://localhost:2501`.

3. **List available capture sources and exit:**
```bash
$ kismet --list-capture-sources
```

4. **Log packets to a pcap file for later analysis:**
```bash
$ sudo kismet -c wlan0 --log-name capture-1 --log-types pcapng
```

5. **Disable the web UI (terminal-only mode):**
```bash
$ sudo kismet -c wlan0 --no-ncurses
```

6. **Use a config file / kismet.conf:**
```bash
$ sudo kismet -c wlan0 -f /etc/kismet/kismet_site.conf
```

## Web UI
+ After starting, browse to `http://localhost:2501`; login user/pass is generated on first run (`~/.kismet/kismet_httpd.conf`).
+ Views show: devices, channel usage, SSID list, alerts (e.g new firmwares, deauth, packet storm).
+ Devices can be filtered / tagged, and data exported (`--export-dot`) to map files.

## Notes
+ Needs a monitor mode capable adapter (see [network adapter] note).
+ Kismet is not offensive — it logs and detects; pair it with Aircrack-ng to crack captured handshakes.
+ On Arch install `kismet` from AUR / `yay -S kismet` ; on Kali, `apt install kismet`.
