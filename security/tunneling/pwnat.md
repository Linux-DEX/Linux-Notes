# Introduction

+ pwnat lets two peers behind separate NATs connect to each other WITHOUT any port forwarding, DMZ, or router config.
+ It works by having the server pretend to be an ICMP TTL-exceeded generator, prompting NATs to open the UDP flow — no "traversal server" in the middle.
+ You get a raw UDP channel (UDP destinations supported) that can then carry your own protocols on top (SSH over UDP-ish, or run over a socat layer).
+ Ideal when you have shell access (or just an app running) on both ends, e.g., exfil/home box reachability behind corporate NAT.

# Commands

1. **Start the pwnat server (the end that will be connected TO):**
```bash
$ sudo pwnat -s 31337
```
+ `-s` = server mode; listens for UDP "clients" arriving through NAT hole-punching on port 31337.

2. **Connect a client (the NAT'd initiator) to the pwnat server:**
```bash
$ sudo pwnat -c localport remote.host.example.com 31337
```
+ Pairs your local UDP port with the remote service through the punched hole.

3. **Typical demo (as in the project's README):**
```bash
$ sudo pwnat -s 31337
$ sudo pwnat 31337 10.5.5.5 8000
```
+ This creates a UDP "socket" on your client machine at port 8000, behaving as if the remote 10.5.5.5:8000 is local (data is relayed).

4. **Run SSH over the resulting channel (wire it to a local port with socat):**
```bash
$ socat TCP-LISTEN:2222,fork,reuseaddr UDP:127.0.0.1:8000
$ ssh -p 2222 user@127.0.0.1
```
+ pwnat carries UDP, so wrap TCP flows locally using socat if you need TCP apps through it.

5. **Debug mode for a first run:**
```bash
$ sudo pwnat -d -s 31337
```

## Options

+ `-s` — server mode: await clients and relay to UDP endpoints.
+ `-c [localPort:remoteIP:remotePort]` — client mode; binds local port to remote UDP endpoint.
+ `-d` — enable debug output (verbosity trick).
+ `proxyport` — the UDP port on which the server listens (31337 in the examples).

## Notes

+ Both hosts should ideally run pwnat with UDP passthrough enabled in their NAT (most ISP NATs pass this); some symmetric NATs still defeat it.
+ Kali may not ship it — `apt install pwnat` if present, else compile from source (it's small: https://github.com/samyk/pwnat); Arch: `yay -S pwnat` or build from the same repo.
+ Requires root (raw ICMP crafting) on at least the server side.
+ The "ICMP TTL exceeded" spoofing is the novel bit: the pwnat server replies from a fake hop, so no third party router is actually contacted.
+ Alternative tools for the same problem: `chisel` (needs one reachable port) or `tinc/WireGuard` — choose pwnat only if truly zero router access exists.
