# Introduction

+ sipsak ("SIP Swiss Army Knife") is a small CLI utility for poking and diagnosing SIP servers.
+ Supports OPTIONS pings, traceroute through SIP proxies, message flooding, user location probing, and text message delivery.
+ Lightweight C tool — useful inside SSH-only environments where heavy frameworks are overkill.

# Commands

1. **Ping a SIP server with OPTIONS (verbose):**
```bash
$ sipsak -vv -s sip:target@192.168.1.10
```

2. **Run a SIP traceroute through proxies/forwards:**
```bash
$ sipsak -T -s sip:user@192.168.1.10
```

3. **Flood a SIP proxy with INVITEs (stress test):**
```bash
$ sipsak -F -s sip:target@192.168.1.10
```

4. **Probe the user location / registrar:**
```bash
$ sipsak -U -s sip:100@192.168.1.10
```

5. **Send an instant message (MESSAGE) to a user:**
```bash
$ sipsak -M -s sip:100@192.168.1.10 -B "hello"
```

## Options

+ `-s sip:uri` — target URI (required for most modes).
+ `-T` — traceroute mode.
+ `-F` — flood mode.
+ `-U` — user location/report mode.
+ `-M` — MESSAGE (IM) mode.
+ `-O` — options (ping) mode with timing.
+ `-p` — remote SIP port.
+ `-v/-vv` — verbosity.

## Notes

+ Exit codes reflect the result: 0 success, 486/488 busy, non-zero otherwise.
+ Traceroute mode is the killer feature for diagnosing where a call silently dies in a proxy chain.
+ On Kali: `apt install sipsak`.
+ On Arch: `pacman -S sipsak` (in community/extra reps).
+ UDP is the default transport; use `-I` for TCP or `-e` for TLS in newer versions.
