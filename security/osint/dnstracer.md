# Introduction

+ dnstracer traces a DNS query through the delegation chain from the root servers down to the authoritative server that actually serves the record
+ Answers the recon question: "who serves (and mis-serves) the answer for this domain?" — useful for finding lame/cached/parent-server ambiguity
+ Also handy to detect DNS caching tricks and to see the full chain, record by record

# Commands

1. **Trace the delegation for a domain (5 retries):**
```bash
$ dnstracer -t 5 example.com
```

2. **Trace a specific record type (e.g. MX):**
```bash
$ dnstracer -q MX example.com
```

3. **Overview of all name servers in the chain (silent mode):**
```bash
$ dnstracer -o example.com
```

# Options

+ `-t <n>` — maximum time to wait for an answer per server
+ `-q <type>` — query type to trace (A, MX, TXT, CNAME...)
+ `-o` — overview of which servers answered instead of full trace detail
+ `-c` — disable local caching / `-C` force re-query (no cache responses)
+ `-s <server>` — start trace from a specific server
+ `-4` / `-6` — force IPv4 or IPv6 transport

# Notes

+ Kali: `apt install dnstracer`
+ Arch: `yay -S dnstracer` (AUR)
+ Output is verbose legacy-style — grep the lines with the last-hop server for the actionable bits
+ Perfect spot tool after dnsrecon/dig happen and a record "looks wrong"; use it to find which authority lies
+ Not a bulk scanner: one domain at a time, intentionally
