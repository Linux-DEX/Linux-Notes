# Introduction
+ rfcat is a Python REPL and library for RF dongles that can transmit and receive on the 300–928 MHz ISM bands (Yard Stick One, RFCat dongle, Chroni…).
+ Scripts live attacks against rolling-code remotes, garage-door openers, TPMS sensors and other sub-GHz protocols.
+ Wraps the IM-ME / RFCat dongle in Python, so you record raw ASK/OOK/FM payloads and send variants back out.

# Commands
1. **Start the interactive RF session:**
```bash
$ rfcat -r
```
+ The `-r` flag opens a REPL connected to the dongle; `d` becomes your dongle object.

2. **Receive packets into a file:**
```bash
$ rfcat -r -s -S -f 315040000 -i
$ d.sniff(data_dump)
```
+ Captures raw IQ/data as frames come in; print frequency, modulation and bytes from the received structs.

3. **Transmit a captured payload:**
```bash
$ d.setFreq(433920000); d.setMdmModulation(MOD_ASK_OOK); d.sendpayload(payload_bytes)
```
+ Sets device frequency/modulation, then bursts your captured (or synthesized) payload.

## Options
+ *-r*        : run in receive-oriented REPL mode
+ *-s*        : start a spectrum/sniff mode
+ *-S*        : save received data
+ *-f*        : initial frequency to tune to
+ *-i*        : interact/enable the interactive show of data

# Notes
+ On Kali: `apt install rfcat`.
+ On Arch: install via AUR (`yay -S rfcat`), requires python3 and usb libs.
+ Hardware: it needs an RFCat-capable dongle such as Yard Stick One — plain RTL-SDR is receive-only.
+ `d.setfreq()`, `d.setMdmModulation(MOD_ASK_OOK)`, `d.setMdmDRate(4800)` tune the signal — the exact bits and speed matter for replay.
+ Common pairing: use `rfcat -r` to capture, save the decoded bytes, then replay with your own framing or fuzz it — keep the mod/drate the same so the device accepts it.
