# resolvectl

`resolvectl` talks to `systemd-resolved`. Use it when resolved manages DNS on this machine. If NetworkManager writes `/etc/resolv.conf` directly, see `linux/networking.md` instead.

```bash
$ resolvectl status
$ resolvectl query example.com
$ resolvectl dns
```

`status` shows which interfaces use which DNS servers and whether DNSSEC or DoT is on. `query` asks resolved for a name. `dns` lists the servers per link.

Check that resolved is running:

```bash
$ systemctl status systemd-resolved
```

For raw DNS against an arbitrary server, use `linux/dig.md`.
