# Introduction
+ btscanner is an ncurses-based interactive Bluetooth scanner that enumerates discoverable devices around you.
+ After a device is found you can drill down: SDP (Services Discovery Protocol) queries enumerate exposed services like OBEX, SPP, HID, AVRCP.
+ Logs data to XML or a specified file so you can keep a survey across sessions.

# Commands
1. **Start the interactive scanner (uses hci0):**
```bash
$ sudo btscanner
```
+ A curses UI opens; hit 'i' to inquiry-scan, 's' to sniff activity, or select a device to pull its SDP records.

2. **Typical workflow inside the UI:**
```bash
$ hciconfig hci0 up
$ sudo btscanner
```
+ In the UI: `q` quit, `i` inquiry, `p` toggle showing paging devices, `s` SDP browse the selected MAC, `d` dump to XML.

3. **Enumerate one device's services non-interactively afterwards:**
```bash
$ sdptool browse 00:11:22:33:44:55
```
+ btscanner shows you the device list; sdptool gives you one MAC's full service record from the shell.

# Notes
+ On Kali: `apt install btscanner`.
+ On Arch: install via AUR.
+ It only sees devices that are discoverable; for hidden or non-discoverable devices use Ubertooth hardware.
+ Needs a `hci0` adapter up: `hciconfig hci0 up && hciconfig hci0 piscan` (piscan for being page-scan/per-scan capable).
+ Found services map directly to next-step attack tools: OBEX → bluesnarfer, SPP/HID → ser2net or HID injection.
