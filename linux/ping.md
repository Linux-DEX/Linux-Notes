# ping

`ping` sends ICMP echo requests and prints round-trip time. Use it to check whether a host answers and how long the path takes.

```bash
$ ping -c 4 <host>
$ ping -c 4 -W 2 <host>
$ ping -c 4 -6 <host>
```

`-c` stops after that many replies. Without it, ping runs until you hit Ctrl-C. `-W` is the wait in seconds for each reply. `-6` forces IPv6 (`ping6` does the same on some systems).

A timeout or 100% loss means this host got no reply. That can be the path, a firewall dropping ICMP, or the remote host down. For a hop-by-hop view, use `linux/tracepath.md`.
