# iw

`iw` shows wireless link state on an interface: SSID, frequency, signal, and bit rate. It does not connect you to a network. For connect and DNS, use NetworkManager in `linux/networking.md`.

```bash
$ sudo pacman -S iw
$ iw dev
$ sudo iw dev <interface> link
$ sudo iw dev <interface> scan | less
```

`iw dev` lists wireless interfaces. `link` is the association to the current AP. `scan` lists nearby BSS entries; it needs root and briefly interrupts traffic on some drivers.

Live signal graphs belong in `linux/wavemon.md`. Link speed of the wired NIC is `linux/ethtool.md`.
