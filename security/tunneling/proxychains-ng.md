# Introduction

+ proxychains-ng (proxychains4) forces applications that have no native proxy support through a SOCKS4/5 or HTTP proxy chain.
+ The standard companion when using pivoting tools (SSH -D, chisel, ligolo listeners): prefix any command and its TCP traffic goes through the proxy.
+ Configured via /etc/proxychains4.conf (or a custom conf with -f); supports proxy chaining, DNS leakage protection, and quiet output.
+ Works by hooking libc (LD_PRELOAD), so it intercepts TCP connect calls of ordinary binaries.

# Commands

1. **Edit the config to point at your proxy:**
```bash
$ sudo vim /etc/proxychains4.conf
```
+ At the bottom set your proxy, e.g. `socks5 127.0.0.1 1080` or `http 127.0.0.1 8080`.

2. **Run a command through the proxy:**
```bash
$ proxychains4 curl http://internal-host:8000/
```
+ Everything TCP from curl now exits through the configured SOCKS/HTTP proxy.

3. **Run nmap through the proxy (full TCP connect scan):**
```bash
$ proxychains4 nmap -sT -Pn -n -p 80,443,3389 10.10.10.5
```
+ Always use `-sT -Pn -n` — raw ICMP/ARP (ping/UDP scans) do not work through a TCP proxy hook.

4. **Use a different config file:**
```bash
$ proxychains4 -f /tmp/my.conf nmap -sT 10.10.10.0/24
```

5. **Run other tools through the proxy:**
```bash
$ proxychains4 rdesktop 10.10.10.7 -u admin -p pass
$ proxychains4 ssh admin@10.10.10.3
```
+ Any dynamically linked binary works; no recompiling required.

## Options

+ `-q` — quiet mode: suppress proxychains banner output (great in scripts).
+ `-f conf` — use an alternate config file.
+ `proxy_dns` (in conf) — route DNS lookups through the proxy to avoid leaks.
+ `strict_chain` / `dynamic_chain` — fail on dead proxy vs skip dead proxies quietly.

## Notes

+ Kali: `apt install proxychains`; Arch: `pacman -S proxychains-ng`.
+ Only TCP and DNS-resolved traffic is proxied — UDP (like nmap -sU) and ICMP will bypass the proxy.
+ Statically-linked binaries (some Go/C tools) ignore LD_PRELOAD hooking — use the tool's own proxy flag instead.
+ Combine with `ssh -D 1080`, chisel `R:socks`, or ligolo-side listeners for the SOCKS endpoint.
