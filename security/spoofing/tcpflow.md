# Introduction
+ tcpflow records TCP sessions and reassembles the full byte stream per flow into individual files.
+ Instead of packet-by-packet output, you get "connection.data" files — great for grabbing payloads.
+ Often used with Burp-like manual analysis, forensics, or grabbing streamed bodies off the wire.
+ Works live from an interface or reads from pcap files afterwards.

# Commands
1. **Reassemble HTTP bodies live from an interface:**
```bash
$ sudo tcpflow -i eth0 -c port 80
```
+ `-c` prints to stdout instead of writing files; add `-e http` style colouring where supported.

2. **Write each TCP flow to its own file (default behaviour on live capture):**
```bash
$ sudo tcpflow -i eth0
```
+ Files appear in the current directory named like `192.168.001.010.05080-192.168.001.020.41414`.

3. **Read a pcap and extract flows from it (offline analysis):**
```bash
$ tcpflow -r capture.pcap
```

4. **Extract only HTTP traffic from a saved capture:**
```bash
$ tcpflow -r capture.pcap port 80
```
+ BPF-syntax filter expressions work in both live and read modes.

5. **Print a packet count/report instead of file payloads:**
```bash
$ sudo tcpflow -i eth0 -C
```

6. **Pipe live reassembled HTTP requests through grep live:**
```bash
$ sudo tcpflow -i eth0 -c port 80 | grep -E '^(GET|POST|Authorization:)'
```

## Options
+ `-i IFACE` — live capture interface.
+ `-r FILE` — read packets from a pcap file.
+ `-c` — print to console instead of files; `-cc` colours client/server differently.
+ `-e SERVICE` — decode a known protocol layer in output (e.g. `http`, `dns`).
+ `-w` — save raw packets alongside reassembled streams.

## Notes
+ Install on Kali: `apt install tcpflow`.
+ Arch: `pacman -S tcpflow`, or `yay -S tcpflow` for AUR variants.
+ Runs great offline — capture with tcpdump first (`tcpdump -w out.pcap`), then carve with tcpflow.
+ Expect a lot of files; build a directory per capture to keep your workspace sane.
+ HTTPS traffic appears as opaque TLS records — use mitmproxy/sslsplit for plaintext instead.
