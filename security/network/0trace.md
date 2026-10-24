# Introduction

- **0trace** performs an internal traceroute **within an already established TCP connection** — captures hops that plain `traceroute` cannot see.
- Works by hijacking/piggybacking the existing datalink from a live listener (e.g., `nc`, `ssh`, `nslookup`) and sniffing how far the TTL-incremented packets travel.
- Useful to traverse firewalls that only accept return traffic on that already-established connection (e.g., Web, 25, 22 open).
- Note: it involves racey packet-injection; a one-shot wrapper `one-punch.sh` simplifies the process.

# Commands

1. **Simplest workflow — open netcat listener, then run:**
```bash
$ nc -l 4444 &
$ sudo 0trace.sh eth0 target.com
```
+ Sniffs all traffic on eth0 toward `target.com` and reports each internal hop found.

2. **Alternative — grab a connection with one-punch wrapper script:**
```bash
$ sudo one-punch.sh eth0 target.com
```
+ one-punch.sh orchestrates opening a TCP connection + running 0trace on eth0.

3. **Trace an already running http connection (browser opened it):**
```bash
$ sudo 0trace.sh eth0 target.com 80
```
+ point 0trace at host/port and observe how many hops inside the network the packets go.

4. **Compare against normal (and closed) traceroute results:**
```bash
$ traceroute target.com
```

## Options

+ `0trace.sh IFACE HOST [PORT]` — primary interface; a wrapper around a small C program.
+ one-punch.sh is an interactive one-call wrapper; respond to menu prompts.
+ The tool needs a live listener on the local host with target port open (e.g., `nc host port`).
+ The subnet it traversed = number of hops matched; hops are printed in pcap order.

## Notes

- Install (Kali): `apt install 0trace` (preinstalled — shared script + C helper).
- Install (Arch): `yay -S 0trace` (AUR) or grab from https://github.com/pentestmonkey/0trace and compile (`make`), copy to `/usr/bin`.
- Many modern kernels (NAT/conntrack) mess with the injected packets; results can be incomplete.
- Better for listening ports on firewalled networks — classic scenarios: `25`, `80`, `443` reverse-traceroute.
- `intrace` (another Kali tool) is the more recent, easier alternative — try that first.
- Requires root; requires a real open TCP connection — no listener = no trace.
