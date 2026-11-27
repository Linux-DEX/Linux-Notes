# netstat

`netstat` lists sockets and routes. Prefer `ss` (`linux/ss.md`). Arch does not install `netstat` by default; it lives in `net-tools`.

```bash
$ sudo pacman -S net-tools
$ netstat -tulpn
$ netstat -rn
```

`-tulpn` is listening TCP/UDP with process names. `-rn` is the routing table with numeric addresses. The same views with current tooling: `ss -tulpn` and `ip route`.
