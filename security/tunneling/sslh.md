# Introduction

+ sslh is a protocol multiplexer: one TCP port serves multiple services (SSH, HTTPS/OpenVPN, XMPP...) by inspecting the first bytes and forwarding to the right backend.
+ Useful when a restrictive network only allows one port (443) — you still reach SSH or OpenVPN hidden behind HTTPS on the same port.
+ Runs as a service (sslh-select/sslh-fork variants); configured via /etc/default/sslh (Debian) or /etc/sslh.cfg (Arch/older).

# Commands

1. **Example /etc/sslh/sslh.cfg with accept/routing rules:**
```bash
$ vim /etc/sslh/sslh.cfg
```
```
listen:
  { host: "0.0.0.0"; port: "443"; }
protocols:
  { name: "ssh";    host: "127.0.0.1"; port: "22";   }
  { name: "https";  host: "127.0.0.1"; port: "8443"; }
  { name: "openvpn";host: "127.0.0.1"; port: "1194";}
```
+ `listen` is the multiplexer's own accept socket; `protocols` are inspection rules with forwarding targets.

2. **Run in foreground to test (sslh-fork mode):**
```bash
$ /usr/sbin/sslh-fork -F /etc/sslh/sslh.cfg
```

3. **Command-line quick test (one-liner, old syntax):**
```bash
$ sudo sslh --http 127.0.0.1:8443 --tls 127.0.0.1:443 --ssh 127.0.0.1:22 --listen 0.0.0.0:4443
```
+ Accepts HTTPS, TLS-shaped SSH, and plain SSH on one listener (port scan gets confused).

4. **Fire it up as a service:**
```bash
$ sudo systemctl enable --now sslh
```

## Options

+ `--http/--tls/--ssh/--openvpn/--xmpp host:port` — per-protocol backends on the CLI.
+ `--listen host:port` — the single inbound multiplexed port.
+ `-n` — numeric output (no DNS lookups) when logging.

## Notes

+ Kali: `apt install sslh`; Arch: `pacman -S sslh`.
+ Pick the right daemon: `sslh-select` (one process, poll) or `sslh-fork` (fork per connection); Debian's init script picks automatically.
+ If the box already runs a web server on 443, bind sslh on 443 and move nginx/etc to loopback, or use a different port.
+ Pair with proxytunnel or stunnel to shape traffic so the first bytes look like a normal TLS handshake.
