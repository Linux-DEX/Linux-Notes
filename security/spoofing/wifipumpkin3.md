# Introduction
+ wifipumpkin3 is a modern framework for setting up rogue access points with MITM capabilities.
+ Supports evil-twin attacks, captive portals, plugin proxies (SSLStrip, DNS spoofing, etc.).
+ A worthy spiritual successor to the old `wifipumpkin` / `fluxion` line of tools.
+ Interactive console (similar to metasploit/BeEF): set options, enable plugins, then start the AP.

# Commands
1. **Launch the wifipumpkin3 interactive console:**
```bash
$ sudo wifipumpkin3
```
+ Opens an interactive prompt after initialization.

2. **Set the wireless interface that will broadcast the rogue AP:**
```bash
wp3 > set interface wlan0
```
+ Interface must support AP mode (check `iw list` for "AP").

3. **Configure the rogue AP name and channel:**
```bash
wp3 > set ssid "Free WiFi Here"
wp3 > set channel 6
```

4. **Enable the captive portal module for credential phishing:**
```bash
wp3 > use misc.extra_captive_portal
wp3 > start
```
+ wifipumpkin3 begins broadcasting, DHCPs clients, and hooks plugin proxies on the fly; `stop` ends the session.

5. **List available modules and check captured credentials:**
```bash
wp3 > show modules
wp3 > dump credentials
```
+ Captured creds through the portal route are displayed if you used the captive portal mode.

## Options
+ `set interface wlan0` — pick the wireless card broadcasting the AP.
+ `set ssid NAME` / `set channel N` — rogue AP identity.
+ `use <module>` — enter module context (captive portals, proxy plugins).
+ `start` / `stop` — control the AP lifecycle and attacks.
+ `show modules` / `show devices` — enumerate available capabilities.

## Notes
+ Install on Kali: `apt install wifipumpkin3` (may be in Kali repositories; check `apt search wifipumpkin3`).
+ Arch or source: clone `https://github.com/mh4x0/WiFi-Pumpkin-3`, then `python3 -m venv` + `pip install` the requirements or `yay -S wifipumpkin3`.
+ Hardware matters: your card must support AP mode and packet injection (Atheros AR9271, Alfa cards are classic choices).
+ Python dependencies get fussy — use the `wifipumpkin3` installer script or a dedicated venv, not system python.
+ Never run against networks you do not own; rogue APs are instantly visible to security tools and admins.
