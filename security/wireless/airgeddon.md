# Introduction
+ airgeddon is a bash-driven, menu-based multi-use wireless auditing framework that glues together aircrack-ng, reaver, bully, hashcat, mdk3 and more.
+ Covers handshake capture and cracking (WPA/WPA2), WEP attacks, WPS pixie dust, PMKID capture, evil-twin / captive-portal phishing, DoS and WPA3-related checks.
+ Curses-style menus with numbered options make it easy to pick an attack chain without memorizing every underlying tool's flags.

# Commands
1. **Launch the interactive menu:**
```bash
$ sudo airgeddon
```
+ It re-launches itself with proper TTY settings; root is required for monitor-mode work.

2. **Typical workflow from the menus:**
```bash
$ sudo airmon-ng start wlan0
$ sudo airgeddon
```
+ Choose the language, select wlan0mon as the target interface, run channel detection, then pick menu 5 "Handshakes menu" → Deauth → Capture.

3. **Menu cheat sheet (top-level options):**
```bash
$ sudo airgeddon -h
```

## Options
+ Most options are chosen in the interactive menus, but common env vars used inside:
+ *-h*            : show help / usage text
+ *MONITOR*       : monitor interface chosen via menu 2
+ *TARGET*        : AP BSSID selected via menu 3 ("Options menu")

# Notes
+ On Kali: `apt install airgeddon` (also pulls most dependencies).
+ On Arch: `yay -S airgeddon` from AUR.
+ It strictly validates that dependencies (aircrack-ng, reaver/bully, hashcat, mdk3…) are installed — install them all before starting.
+ Run it from a terminal (not a GUI terminal emulator) for cleaner curses output; tmux or screen works well.
+ PMKID capture (menu 4 "Handshake PMKID") gets the hash with no deauth on clients — often the least noisy way to crack WPA2.
