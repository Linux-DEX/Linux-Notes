# Introduction

+ sshuttle is the "poor man's VPN": transparently routes traffic over SSH without needing special VPN daemons or client-side kernel hacks beyond iptables.
+ Requires only SSH access (a normal user is enough — no root needed server-side); it forwards the network, not just ports.
+ Supports DNS routing (`--dns`), subnet exclusion (`-x`), auto-host discovery (`--auto-nets`), and rsync/python-less operation (it uploads a small python stub at runtime).
+ Great for quick access to an internal network after getting credentials or a key on a jump box.

# Commands

1. **Route an entire target network through the SSH jump:**
```bash
$ sshuttle -r user@10.0.0.1 10.0.0.0/24
```
+ Starts routing your local traffic for 10.0.0.0/24 over SSH (prompts for sudo locally to add rules).

2. **Route everything including DNS (full VPN feel):**
```bash
$ sshuttle -r user@10.0.0.1 0.0.0.0/0 --dns
```
+ `--dns` sends resolver queries to the remote DNS server (usually resolved from /etc/resolv.conf on the remote).

3. **Automatically detect remote subnets:**
```bash
$ sshuttle -r user@10.0.0.1 --auto-nets
```
+ sshuttle sniffs the remote routing table and grabs every interesting subnet for you.

4. **Exclude a specific host/subnet from the tunnel:**
```bash
$ sshuttle -r user@10.0.0.1 0.0.0.0/0 -x 10.0.0.1
```
+ `-x` keeps the SSH host's own address (or any other) out of the tunnel.

5. **Run with an SSH private key and custom port:**
```bash
$ sshuttle -r user@10.0.0.1 -e "ssh -i id_rsa -p 2222" 10.10.0.0/16
```

## Options

+ `-r user@host` — remote SSH server to tunnel through.
+ `--dns` — also tunnel DNS queries through the tunnel.
+ `-x subnet` — exclude a subnet/host from capture.
+ `--auto-nets` — auto-discover subnets on the remote side.
+ `-e cmd` — custom ssh command (keys, ports, ProxyJump).
+ `--listen-on-addr` / `--method tproxy` — advanced modes for transparent proxying.

## Notes

+ Local sudo/root is required (iptables rules); on the remote a plain SSH account suffices since python is streamed/executed as the SSH user.
+ Kali: `apt install sshuttle`; Arch: `pacman -S sshuttle`.
+ Use `--method tproxy` in newer versions for UDP support and more reliable capture.
+ If DNS breaks, confirm `--dns` and that /etc/resolv.conf on the remote points somewhere useful.
+ It does not work over Windows OpenSSH or on hosts without python; fall back to a SOCKS tunnel (ssh -D) then.
