# Introduction

+ proxytunnel tunnels arbitrary TCP through an HTTP(S) proxy (CONNECT method), letting you punch through corporate web proxies.
+ Classic combos: SSH through the office proxy, or surf internal services from a box with only outbound HTTP(S) allowed.
+ Can run as a daemon muxing several ports; supports NTLM/auth'd proxies, custom CONNECT headers, and HTTPS-style proxies.
+ Typically used on the command line or via SSH's `ProxyCommand` option.

# Commands

1. **Tunnel TCP through an HTTP proxy to a target:**
```bash
$ proxytunnel -p PROXY:8080 -d target.example.com:22 -a 20022
```
+ Local port 20022 now connects to target.example.com:22 through the proxy.

2. **Use it as an SSH ProxyCommand:**
```bash
$ ssh -o ProxyCommand="proxytunnel -p PROXY:8080 -d %h:%p" user@target
```

3. **Authenticated proxy (basic auth):**
```bash
$ proxytunnel -p PROXY:8080 -d target:22 -a 20022 --proxyauth user:pass
```

4. **NTLM-authenticated MS-style proxy:**
```bash
$ proxytunnel -p PROXY:8080 -d target:22 -a 20022 -N
```

5. **Verbose/diagnostic pass (see the CONNECT exchange):**
```bash
$ proxytunnel -v -p PROXY:8080 -d target.example.com:80 -a 8081
```

## Options

+ `-p proxyhost:port` — the HTTP(S) proxy to hop through.
+ `-d dsthost:dstport` — the final TCP destination behind the proxy.
+ `-a localport` — local listening port for the tunnel.
+ `--proxyauth user:pass` — basic-auth credentials for the proxy; `-N` switches to NTLM.
+ `-v` — verbose CONNECT trace; `-E` to ask for SSL-wrapped proxy connections.

## Notes

+ Kali: `apt install proxytunnel`; Arch: `pacman -S proxytunnel` (or `yay -S proxytunnel-git`).
+ Requires a proxy that allows CONNECT to arbitrary ports — many corporate proxies limit it to 443; in that case tunnel to a :443-bound SSH/target service.
+ Look at the response codes in verbose mode: `200` = connected; `403` = CONNECT denied (try port 443).
+ For HTTPS-style interception proxies, use `-E` for TLS on the proxy leg.
+ Works cleanly with OpenSSH's ProxyCommand (also inside ~/.ssh/config with `ProxyCommand proxytunnel -p %h:%p ...` patterns).
