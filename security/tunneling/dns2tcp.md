# Introduction

+ dns2tcp is a DNS tunnel for plain TCP: it relays raw TCP connections (SOCKS, SSH, HTTP...) over DNS TXT/CNAME/KEY records.
+ Two pieces: `dns2tcpd` (the authoritative-side server) and `dns2tcpc` (the client on the target); lightweight and unencrypted — tunnel your own SSH over it.
+ Works best when you control DNS records and can point NS delegation for a subdomain at your server.
+ Older but very stable (packaged in Kali), scriptable with a tiny footprint on the client.

# Commands

1. **Create the server config /etc/dns2tcpd.conf:**
```bash
$ cat /etc/dns2tcpd.conf
```
```
listen = 0.0.0.0
port = 53
user = nobody
chroot = /tmp
domain = mytunnel.example.com
key = secretkey123
resources = ssh:127.0.0.1:22,http:127.0.0.1:8080
```

2. **Start the server (foreground):**
```bash
$ sudo dns2tcpd -F -f /etc/dns2tcpd.conf
```

3. **Create the client config (~/.dns2tcpc) with domain/key/server, then test:**
```bash
$ vim ~/.dns2tcpc
$ dns2tcpc -z mytunnel.example.com -k secretkey123
```
+ Typical client conf: `domain = mytunnel.example.com`, `key = secretkey123`, `server = 8.8.8.8`.

4. **Open a local TCP port relaying SSH through the tunnel:**
```bash
$ dns2tcpc -z mytunnel.example.com -r ssh -l 2222
```

5. **Run a SOCKS proxy over DNS (`-r socks -l 1080`) and use it with proxychains4.**

## Options

+ `-z domain` — tunnel domain for the client.
+ `-r resource` — which resource (from the server's `resources=` line) to use.
+ `-l localport` — local listening port opened by dns2tcpc.
+ `-k key` — shared key (must match both ends); `-c` compression, `-d N` verbosity.

## Notes

+ Kali: `apt install dns2tcp`; Arch: it's in AUR — `yay -S dns2tcp`.
+ No encryption on the transport — ALWAYS tunnel SSH/SOCKS over the tunnel rather than raw traffic.
+ Throughput drops through slow resolvers; use low TTLs on the tunnel domain to avoid stale cached answers.
+ Proxychains4 against the SOCKS resource is a common pattern.
