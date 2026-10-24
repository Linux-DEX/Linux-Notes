# Introduction
+ Fern WiFi Cracker is a Python/Qt GUI for wireless security auditing — it attacks and cracks WEP, WPA/WPA2 and WPS networks from a single window.
+ It wraps aircrack-ng, reaver and other command-line backends behind menus, and supports saving sessions so you can resume an audit later.
+ Also offers client hijacking, MAC spoofing, and vulnerability-based attacks against weak soft routers.

# Commands
1. **Launch the GUI:**
```bash
$ sudo fern-wifi-cracker
```
+ Needs root to manage interfaces and run the attack backends.

2. **Prepare a monitor interface before starting Fern:**
```bash
$ sudo airmon-ng start wlan0
```
+ Inside Fern: select the monitor interface from the dropdown, hit Scan, pick a network from the results, then use the WEP / WPA / WPS buttons in the right panel to attack it.

3. **Cracked results are kept between runs:**
+ The internal database stores the SSID, key type and recovered key; use the "Show cracked" area or the session management menu to revisit past attacks.

# Notes
+ On Kali: `apt install fern-wifi-cracker`.
+ On Arch: `yay -S fern-wifi-cracker` (AUR package), or run the upstream Python script in a venv.
+ It is GUI-only — there is no meaningful CLI/headless mode, so plan on a desktop or X forwarding session.
+ You still need a monitor-capable adapter; Fern will not enable monitor mode for every chipset automatically.
+ Good entry point for beginners before graduating to the aircrack-ng/airgeddon command-line workflow.
+ Needs Python Qt bindings; on headless boxes expect to add `xauth`/X-forwarding if you SSH in.
+ Run it from a dedicated audit box: several of its backends kill network services, so expect disruption on the host.
+ For scripted/repeatable audits, prefer wifite or airgeddon instead — Fern is best for interactive, ad-hoc work.
