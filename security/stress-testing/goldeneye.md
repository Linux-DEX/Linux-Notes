# Introduction

+ GoldenEye is an HTTP DoS / stress testing tool (keepalive + slowloris variant), written by Janusz Wigowsky.
+ Uses KeepAlive + NoCache multi-threaded connections with randomized user agents to hold server sockets open.
+ Python script — no dependencies, ideal for quick burst tests against small web apps.
+ Comes with `goldeneye.py` plus a `util.py` for range/flood-count option parsing.

# Commands

1. **Launch a basic DoS against a URL:**
```bash
$ ./goldeneye.py http://target
```
+ Defaults to ~10 workers with random user agents.

2. **Customize worker count, sockets, and method:**
```bash
$ ./goldeneye.py http://target -w 10 -s 100 -m random
```
+ `-w` workers, `-s` sockets per worker, `-m` HTTP method trick.

3. **Test TLS (HTTPS) target:**
```bash
$ ./goldeneye.py https://target -n 100 -c 30
```

4. **Run for a fixed duration:**
```bash
$ ./goldeneye.py http://target -d 60
```

5. **Use a specific HTTP verb for the flood:**
```bash
$ ./goldeneye.py http://target -m post
```

## Options

+ `-w N` — number of concurrent workers.
+ `-s N` — sockets per worker.
+ `-m METHOD` — GET/POST/random/prefixed random.
+ `-u UA` — user agent string (default: random).
+ `-d secs` — duration in seconds.
+ `-n N` — total connections limit.
+ `-c N` — connections per second ramp.

## Notes

+ Works best against apps that wait for full headers (slowloris-style) — not against DDoS-tolerant CDNs.
+ Fix with a reverse proxy (nginx `client_body_timeout`/`header` timers), Cloudflare, or mod_reqtimeout.
+ On Kali: `apt install goldeneye` (or clone from GitHub: `git clone https://github.com/jseidl/GoldenEye`).
+ On Arch: `yay -S goldeneye` (AUR).
+ Check the server access log — sockets appear as long-lived GETs/POSTs with random UAs.
