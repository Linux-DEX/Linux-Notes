# Introduction
+ freeradius-wpe is a patch to FreeRADIUS (WiFi's standard RADIUS server) that logs inner credentials of 802.1X clients trying to authenticate through your fake AP.
+ Works together with hostapd or a rogue-AP setup so laptops/phones that connect send their PEAP/EAP-TTLS/GTC credentials straight to your log file.
+ It is the go-to evil-twin enterprise-AP tool: run it, serve an open/WPA2-Enterprise SSID, and watch credentials pour in.

# Commands
1. **Run the patched FreeRADIUS on an interface:**
```bash
$ sudo freeradius-wpe -i wlan0
```
+ Then run hostapd manually with a `wpa-eap` network definition pointing at it as `auth_server_*`.

2. **Watch the credential log while a client connects:**
```bash
$ tail -f /var/log/freeradius-wpe.log
```
+ Every PEAP/GTC username and password, MS-CHAP inner challenge, and EAP identity appears here as soon as the client authenticates.

3. **Server config is at:**
```bash
$ cat /etc/freeradius-wpe/wimod_eap.conf
```
+ Edit `inner-server` modules there to tune which EAP types fall through to the log.

## Options
+ *-i*   : wireless (or wired) interface the RADIUS server listens on/behind
+ *-f*   : foreground mode
+ *-l*   : alternate log file path
+ *-v*   : verbose output

# Notes
+ On Kali: `apt install freeradius-wpe`.
+ On Arch: install via AUR or build the patched FreeRADIUS from source (gcc patch from the WiX project).
+ It only logs, it does not yet create the rogue AP itself — combine it with a hostapd config or airbase-ng for the AP side.
+ Enterprise devices that validate server certificates will refuse PEAP unless you get your cert trusted — unmanaged BYOD phones usually just accept it.
+ Protect the log; it contains plaintext enterprise passwords and is gold in post-90s deployments still using PEAP-GTC.
