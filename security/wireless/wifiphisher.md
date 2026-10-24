# Introduction
+ Wifiphisher is a rogue access-point framework that automates evil-twin attacks with custom phishing portals.
+ It deauthenticates clients off the real AP, spins up a fake open AP plus a captive portal, and serves a themed phishing page (e.g. "router firmware update" password prompt).
+ Includes many ready phishing scenarios (firmware upgrade, OAuth login pages, browser extension pages) and extension-based jamming via its Wifides/Extensions system.

# Commands
1. **Run an evil twin with a phishing page:**
```bash
$ sudo wifiphisher -i wlan0 -e MyHomeNet -p firmware-upgrade
```
+ `-e` is the ESSID to clone, `-p` the phishing scenario/template from the scrollable chooser.

2. **Fully automated mode (pick AP + page interactively or auto):**
```bash
$ sudo wifiphisher -a
```
+ Auto mode spawns the phishing AP and selects templates without prompting where possible.

3. **Jam all traffic on the target ESSID (deauth all clients):**
```bash
$ sudo wifiphisher -i wlan0 -e MyHomeNet --lure10
```
+ Options like `--no AP clone` / extension flags control whether clients are knocked off and forced onto the rogue AP.

## Options
+ *-i*   : wireless interface to use for the attack (managed mode)
+ *-a*   : auto mode, minimal interaction
+ *-e*   : ESSID of the network to impersonate
+ *-p*   : phishing template name (run man wifiphisher for full list)
+ *-b*   : deauth clients off this many APs before the phishing kicks in

# Notes
+ On Kali: `apt install wifiphisher`.
+ On Arch: install via AUR (`yay -S wifiphisher`).
+ Two wireless cards make the job far easier (one to deauth, one for the rogue AP) — many chipsets cannot do both at once.
+ The rogue AP's SSID and BSSID mimic the real one; watch for HTTPS certificate warnings as the only defense that reliably wins here.
+ Captured credentials print live on the console; wifiphisher logs them to its logs directory.
