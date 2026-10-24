# Introduction

+ udptunnel encapsulates TCP packets inside UDP datagrams — useful when only UDP egress is permitted and you need a TCP-service tunnel.
+ Client/server model: one side listens, the other connects; each TCP connection maps to a UDP pseudo-session with its own addressing/repair (the protocol reorders as needed).
+ Old-school but effective: the transport is raw UDP, so UDP-restrictive firewalls won't notice your TCP.
+ Typically combined with sshd or socat on the far end to actually deliver TCP services.

# Commands

1. **Start the udptunnel server (listen on UDP 31337):**
```bash
$ sudo udptunnel -s 31337
```

2. **Run the client pointing at the server's UDP port:**
```bash
$ sudo udptunnel -c TARGET_IP 31337
```
+ The pair is now linked by UDP; each TCP connection is encapsulated inside that UDP flow.

3. **Wrap actual TCP through the tunnel with socat on both ends:**
```bash
$ socat TCP-LISTEN:2222,fork,reuseaddr EXEC:./udptunnel -c ...
```
+ Check your build options — many distros ship udptunnel without a built-in TCP relay; combine with socat/nc for delivery.

4. **Demo end-to-end tunnel of SSH via UDP-only path:**
```bash
$ udptunnel -s 31337 &
$ udptunnel -c ATTACKER_IP 31337
$ ssh -p 2222 user@127.0.0.1
```

## Options

+ `-s port` — server/listener mode (UDP port to bind).
+ `-c IP port` — client mode; contacts the server's UDP port.
+ `-v` — verbose/debug mode (shows encapsulated packets).
+ Some builds add `-x` for XOR obfuscation of payload — check `-h` on your package version.

## Notes

+ Install: not in every Kali repo — try `apt install udptunnel`; Arch is likely AUR (`yay -S udptunnel`), else build from source (tiny C project).
+ Requires root for raw packet encapsulation (it intercepts TCP at the network layer in the classic implementation).
+ UDP gives no reliability by itself — udptunnel handles retransmission internally, but performance degrades heavily on lossy links.
+ For modern needs, prefer WireGuard/UDP-based VPN or chisel — udptunnel is a niche tool, best kept for legacy CTF-style scenarios where only raw UDP passes.
+ Verify flow with `tcpdump -n udp port 31337` or netcat connectivity tests before blaming the tunnel.
