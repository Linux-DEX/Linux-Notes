# Introduction
+ spooftooph spoofs (clones or randomizes) the Bluetooth name, class of device and MAC address of your local Bluetooth adapter.
+ Key for Bluetooth attacks that depend on device identity: emulate a known headset, car kit, or your victim's already-trusted device.
+ Works on BlueZ-adapters (hci0, hci1 ...) and can rotate identities continuously to stay evasive.

# Commands
1. **Clone the identity of a specific device:**
```bash
$ spooftooph -i hci0 -a -m 00:11:22:33:44:55 -n "Jawbone Era" -c 0x200404
```
+ `-m` sets a MAC, `-n` a name, `-c` a device class hex code; `-a` says "apply automatically without asking".

2. **Generate a completely random identity:**
```bash
$ spooftooph -i hci0 -r
```
+ `-r` randomizes all three (MAC, name, class) in one shot.

3. **Clone the identity of a nearby device by its info:**
```bash
$ spooftooph -i hci0 -c hci1
```
+ One hci can copy from another adapter's current identity.

## Options
+ *-i*   : interface to spoof (hci0, hci1 …)
+ *-a*   : auto-apply — skip the confirmation prompt
+ *-m*   : MAC address to set
+ *-n*   : device name to set
+ *-c*   : class of device (hex code PER the Bluetooth spec)
+ *-r*   : randomize everything

# Notes
+ On Kali: `apt install spooftooph`.
+ On Arch: install via AUR.
+ You usually need the adapter DOWN: `hciconfig hci0 down && spooftooph ... && hciconfig hci0 up` for the change to stick.
+ The class-of-device byte matters for exploitation: some attacks (bluebugging-era) only trigger against phone/headset classes.
+ Pair with macchanger-style thinking — spoof *before* running hcitool scan / btscanner probes so your identity stays yours.
