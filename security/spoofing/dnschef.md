# Introduction
+ dnschef is a configurable fake DNS proxy — a DNS "MITM" for targeted DNS spoofing.
+ It can answer all domains with the same fake IP, per-domain fake records, or act as a transparent proxy forwarding everything.
+ Runs as a small Python server, so it drops easily on a hacked host or MITM box.
+ Perfect for captive-portal style attacks that need redirecting e.g. example.com to your payload server.

# Commands
1. **Spoof a specific domain to a chosen IP (forward everything else normally):**
```bash
$ dnschef --fakedomains example.com --fakeip 192.168.1.10
```
+ Queries matching example.com get 192.168.1.10; others are proxied to a real nameserver.

2. **Spoof everything with a single catch-all IP:**
```bash
$ dnschef --fakeip 192.168.1.10
```
+ Every A/AAAA to any domain now resolves to your fake IP.

3. **List multiple domains to fake:**
```bash
$ dnschef --fakedomains example.com,example.net --fakeip 192.168.1.10
```

4. **Listen on a specific interface (or all):**
```bash
$ dnschef --fakeip 192.168.1.10 --interface 0.0.0.0
```

5. **Forward proxied queries to a specific nameserver:**
```bash
$ dnschef --fakedomains example.com --fakeip 192.168.1.10 --nameservers 8.8.8.8
```

6. **Log every query and response verbosely:**
```bash
$ dnschef --fakeip 192.168.1.10 -q
```

## Options
+ `--fakedomains DOMAIN[,DOMAIN...]` — restrict spoofing to named domains.
+ `--fakeip IP` — the A record answer for spoofed queries.
+ `--fakeipv6 IP` — IPv6 equivalent for AAAA answers.
+ `--interface IP` — bind address (default all interfaces).
+ `--port PORT` — listen port (default 53, needs root below 1024).
+ `--nameservers IP[,IP...]` — upstream real DNS for non-spoofed queries.
+ `-q` / `--quiet` — log each query and response to stdout as they happen.

## Notes
+ Install on Kali: `apt install dnschef`.
+ Arch: `yay -S dnschef` (often in AUR) or install via `pip3 install dnslib`-style manual setup from upstream.
+ Point victims at it: DHCP DNS override, `dnsspoof -f hosts.txt`, or captive-portal DNS redirection.
+ Combo: `dnschef --fakeip X` + a web server on same IP → every victim web request lands on your server.
+ Requires root only if listening on port 53; use `--port 5353` + root-less for lab testing.
