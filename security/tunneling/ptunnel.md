# Introduction

+ ptunnel tunnels TCP over ICMP echo request/reply packets — a trick for networks where ICMP is the only protocol that crosses the firewall.
+ The ptunnel proxy opens real TCP connections to targets; the client speaks to it through ICMP, letting you SSH/RDP/browse through ping traffic.
+ Classic use case: hop into an internal network disguised as pings, dodging devices that filter inbound TCP but permit ICMP.
+ Throughput is modest, but latency is fine for SSH and recon-grade activities.

# Commands

1. **Classic server (proxy) form on a Linux box:**
```bash
$ sudo ptunnel -s -c
```
+ `-s` = run as the ICMP "server"/proxy side; `-c` binds the capture interface.

2. **Start the client mapping a local port through the ICMP tunnel:**
```bash
$ sudo ptunnel -p SERVER_IP -lp 2222 -da TARGET_IP -dp 22
```
+ All traffic to 127.0.0.1:2222 is now a tunnel to TARGET_IP:22 over ICMP.

3. **Use the tunnel as if it were a plain port-forward:**
```bash
$ ssh -p 2222 user@127.0.0.1
```

4. **Set a shared password and/or verbose debug (both ends must match):**
```bash
$ sudo ptunnel -p SERVER_IP -lp 2222 -da TARGET_IP -dp 22 -x mypass -v
```

## Options

+ `-p host` — the ptunnel server (proxy) to tunnel through.
+ `-lp port` — local listening port opened by the client.
+ `-da host` / `-dp port` — the destination address/port behind the proxy.
+ `-x password` — shared secret between client and proxy.
+ `-c iface` — capture from a given interface (some builds); `-v` verbosity.

## Notes

+ Kali: `apt install ptunnel`; prefer `ptunnel-ng` (the actively maintained successor): `yay -S ptunnel-ng` on Arch.
+ Both ends need root/CAP_NET_RAW since ICMP raw sockets are privileged.
+ The proxy and destination are different machines: `-p` is the tunnel endpoint, `-da` is where the proxy then connects onward — use the proxy box to pivot into the target network.
+ ICMP must be genuinely bidirectional; stateful filtering that mangles replies will break the tunnel.
+ Prefer ptunnel-ng for better NAT handling and packet-size tuning in real engagements.
