# Introduction
+ cowpatty is a WPA-PSK dictionary attack tool that cracks WPA/WPA2-PSK passphrases from a captured four-way handshake.
+ It can precompute a hash database of a wordlist per SSID (with genpmk) so repeated attacks against the same network run far faster.
+ Works on 802.11 captures (pcap/tcpdump format) from airodump-ng or any sniffer.

# Commands
1. **Crack a captured handshake with a wordlist:**
```bash
$ cowpatty -r capture.cap -f /usr/share/wordlists/rockyou.txt -s MyHomeNet
```
+ `-s` is the target SSID, `-r` the pcap file with the handshake, `-f` the dictionary.

2. **Precompute PMKs for a wordlist/SSID pair:**
```bash
$ genpmk -f wordlist.txt -d pmk-hashdb -s MyHomeNet
```
+ Creates `pmk-hashdb` with a PMK per password for that SSID.

3. **Crack using the precomputed hash database:**
```bash
$ cowpatty -r capture.cap -d pmk-hashdb -s MyHomeNet
```
+ Much faster than re-running the full wordlist, but tied to a single SSID.

## Options
+ *-r*      : capture file with a WPA handshake
+ *-f*      : wordlist (dictionary) file
+ *-d*      : precomputed PMK hash database from genpmk
+ *-s*      : SSID of the access point
+ *-c*      : only check the capture for a valid handshake (no cracking)
+ *-v*      : verbose output

# Notes
+ On Kali: `apt install cowpatty`.
+ On Arch: `pacman -S cowpatty`, otherwise install via AUR.
+ Capture the handshake first with aircrack-ng: `airodump-ng -c <ch> --bssid <mac> -w capture wlan0mon`.
+ Precomputing only pays off if you attack the same SSID with many wordlists or many times.
+ For modern GPU cracking prefer hashcat mode 22000 (hashes via hccapx/22000); cowpatty stays useful for quick CPU jobs.
