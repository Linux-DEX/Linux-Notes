# ss

`ss` lists sockets on this machine. It replaces `netstat`. It ships with `iproute2`.

```bash
$ ss -tulpn
$ ss -tp
```

`-t` TCP, `-u` UDP, `-l` listening, `-p` process name, `-n` numeric addresses (no DNS). `-tulpn` is listening ports with the process that owns each one. `-tp` without `-l` is established TCP connections.

Show only one port:

```bash
$ ss -tulpn sport = :22
```

The old `netstat` note is `linux/netstat.md`. Prefer `ss`.
