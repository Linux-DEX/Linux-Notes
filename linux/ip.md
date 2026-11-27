# ip

`ip` shows and changes addresses, links, routes, and the neighbour (ARP) cache. It ships with `iproute2`, which Arch installs by default.

```bash
$ ip addr
$ ip link
$ ip route
$ ip neigh
```

`ip addr` (`ip a`) lists addresses on each interface. `ip link` lists interfaces and whether each one is up. `ip route` is the routing table; the default gateway sits on the `default` line. `ip neigh` is the ARP/NDP cache, the same information as the old `arp -a`.

Bring a link up or down:

```bash
$ sudo ip link set <interface> up
$ sudo ip link set <interface> down
```

For Wi-Fi connect, address, and DNS through NetworkManager, use `linux/networking.md`. For link speed and driver, use `linux/ethtool.md`.
