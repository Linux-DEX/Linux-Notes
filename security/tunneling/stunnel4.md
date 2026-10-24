# Introduction

+ stunnel4 wraps plain, unencrypted TCP services inside an SSL/TLS tunnel — a drop-in encryption layer without touching the service itself.
+ Two classic modes: server side (accepts TLS, forwards to a local plaintext port) and client side (accepts plaintext, forwards over TLS).
+ Uses an ini-style /etc/stunnel/stunnel.conf; needs serverside cert/key (stunnel can generate a test one if none exists).
+ Common in pentesting to make internal services TLS-flavored or to hop a TLS-only egress path.

# Commands

1. **Enable stunnel4 and edit the config:**
```bash
$ sudo systemctl enable stunnel4
$ sudo vim /etc/stunnel/stunnel.conf
```
+ Debian/Kali: the service is `stunnel4`; config in `/etc/stunnel/stunnel.conf` or service blocks in `/etc/stunnel/conf.d/`.

2. **Basic server-side tunnel (accept TLS :443, forward to plaintext :22):**
```bash
$ cat /etc/stunnel/stunnel.conf
```
```
[ssh-over-tls]
accept = 0.0.0.0:443
connect = 127.0.0.1:22

[client-leg]
client = yes
accept = 127.0.0.1:2222
connect = myserver:443
```
+ `client = yes` marks the client side (outbound TLS); servers (like `[ssh-over-tls]`) expect incoming TLS.

3. **Generate a quick self-signed cert, run for debugging, or validate syntax:**
```bash
$ openssl req -new -x509 -days 365 -nodes -out /etc/stunnel/stunnel.pem -keyout /etc/stunnel/stunnel.pem
$ sudo stunnel4 -f -D debug /etc/stunnel/stunnel.conf
$ sudo stunnel4 -test -D info /etc/stunnel/stunnel.conf
```
+ Ensure `cert = /etc/stunnel/stunnel.pem` appears in the config for server mode.

## Options

+ `accept = IP:port` — where stunnel listens.
+ `connect = host:port` — where traffic is forwarded after (un)wrapping TLS.
+ `client = yes` — client mode (outbound TLS to `connect`).
+ `cert = path` / `key = path` — server certificate/key files.
+ `verify = 2` + `CAfile = path` — enforce certificate checking; `-f` / `-D debug` for foreground debugging.

## Notes

+ Kali: `apt install stunnel4`; Arch: `pacman -S stunnel` (yes, the package is `stunnel`).
+ Server mode needs `cert` + `key` — client mode usually needs neither.
+ Watch for SELinux/AppArmor port and file restrictions (stunnel refuses world-readable keys).
+ Classic CTF example: expose SSH or an internal share through a TLS-tunneled port; chain with socat/proxychains afterward.
