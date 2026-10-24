# Introduction
+ hexinject is a raw packet injector and sniffer driven by hex strings — you control the exact bytes.
+ Comes with companion tools: `pent` (packet extraction tool), `hexinject` (injection), `prettypacket` (packet disassembler).
+ Good for injecting hand-crafted or replayed frames when you want no protocol smarts getting in the way.
+ Tiny footprint, Linux-only, uses raw sockets; runs from the command line with no config files.

# Commands
1. **Inject raw packets from a binary file onto an interface:**
```bash
$ hexinject -i eth0 -p
```
+ With `-p payload.bin` style you supply your raw frame; `hexinject -i eth0 -p payload.bin` injects that exact byte payload.

2. **Rebuild a payload from hex bytes (pipe it in as raw hex):**
```bash
$ echo "0000" | hexinject -i eth0
```
+ Feed any bytes/frames you like — e.g. grab a valid frame from Wireshark ("Copy as hex stream") and pipe it in.

3. **Sniff live traffic and print raw frames as hex to stdout (opposite mode):**
```bash
$ sudo hexinject -s -i eth0
```

4. **Use prettypacket to decode a captured frame (companion tool):**
```bash
$ prettypacket -e < frame.hex
```
+ Municiplally pretty-prints Ether/IP/TCP headers in a readable tree.

5. **Use pent (packet extraction tool) to dump payloads from a stream:**
```bash
$ sudo pent -i eth0 | less
```

6. **Inject with a spoofed source (raw socket mode):**
```bash
$ sudo hexinject -i eth0 -I
```
+ `-I` injects "interface-layer" frames bypassing normal socket/IP processing where available.

## Options
+ `-i IFACE` — network interface to use for inject/sniff.
+ `-p [FILE]` — inject raw packet bytes from payload (from file or stdin).
+ `-s` — sniff mode: read and dump packets as raw hex.
+ `-I` — inject mode without IP-layer assistance (raw frames).
+ `-f FILTER` — BPF filter for sniff mode.

## Notes
+ Install on Kali: `apt install hexinject` — brings hexinject, pent, prettypacket together.
+ Arch: may need the AUR — `yay -S hexinject` or build from the upstream repo.
+ Wireshark's "Copy → ...as Hex Stream" is your fastest source of realistic frame bytes.
+ Raw injection will not pass switches with port security or MAC-filtering enabled.
+ Check the man page (`man hexinject`) — flags vary slightly between versions.
