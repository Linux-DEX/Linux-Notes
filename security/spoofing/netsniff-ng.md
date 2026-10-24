# Introduction
+ netsniff-ng is a high-performance, zero-copy Linux packet sniffer and analyzer.
+ Tries to beat libpcap-based tools on throughput by avoiding kernel/user copies where possible.
+ Part of a toolkit: `trafgen` (packet generator), `bpftool` (filter compiler), `flowtop`, `ifpps`, `curvetun`.
+ Best on Linux; uses `pcap` files captured from the wire or dumps traffic to disk.

# Commands
1. **Sniff live packets on an interface (stdout, pretty-printed):**
```bash
$ sudo netsniff-ng --in eth0 --out dump.pcap
```
+ Also use `--print` mode for human-readable decoding straight to terminal.

2. **Capture to a pcap in ring-buffer mode (keeps last N bytes, like tcpdump -W):**
```bash
$ sudo netsniff-ng --in eth0 --ring --out ring.pcap
```

3. **Replay / analyze a saved pcap with stats printed:**
```bash
$ netsniff-ng -r packet.cap
```
+ `-r` reads the file and dumps decoded packets and summary statistics.
+ This is exactly the syntax you will hear in reference docs: `netsniff-ng --in eth0 -r packet.cap`.

4. **Read a pcap and print packets to the screen:**
```bash
$ netsniff-ng -i packet.cap --print
```

5. **Generate traffic with trafgen (companion tool) — replay a config file:**
```bash
$ sudo trafgen --in trafgen.cfg --out eth0 --rate 10mbps
```
+ trafgen.cfg is a scripted packet definition (raw header values, packet counts, etc.).

6. **Compile a BPF filter with bpftool (companion) — useful for high-speed capture:**
```bash
$ bpftool ether 'tcp port 80' -o ./bpf.o
$ sudo netsniff-ng --in eth0 --filter ./bpf.o
```
+ bpftool compiles the filter into BPF instructions so netsniff-ng can run it natively.

## Options
+ `--in DEV/FILE` — capture from interface or read pcap.
+ `-r FILE` — read and analyze a pcap file (shorthand used with `-r packet.cap`).
+ `--ring` — use zero-copy RX ring buffer for max throughput.
+ `--print` — decode and print packets to stdout.

## Notes
+ Install on Kali: `apt install netsniff-ng` (pulls in trafgen, bpftool, flowtop, ifpps).
+ Arch: `pacman -S netsniff-ng` or `yay -S netsniff-ng-git` for development builds.
+ Zero-copy means fewer dropped packets at high rates — use `--ring` on gigabit+ links.
+ Companion tools: `flowtop` (curses TCP flow view, `sudo flowtop`), `ifpps` (per-interface CPU/IRQ stats, `sudo ifpps eth0`).
+ Homepage: https://netsniff-ng.org/ — the wiki has excellent trafgen config examples.
