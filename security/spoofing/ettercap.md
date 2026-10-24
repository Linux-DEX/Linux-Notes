# Introduction
+ ettercap is a classic suite for man-in-the-middle attacks on LANs, best known for ARP poisoning.
+ It can sniff live connections, filter/modify packets on the fly, and inject content into HTTP sessions.
+ Ships with a plugin system and supports character-by-character content pushing into connections.
+ The `ettercap-text-only` package is the curses/CLI flavour if you do not want the GTK GUI.

# Commands
1. **Run a classic ARP poisoning MITM between a target and the gateway, in text mode:**
```bash
$ sudo ettercap -T -M arp:remote /192.168.1.50// /192.168.1.1//
```
+ `-T` = text UI, `-M arp:remote` = ARP poisoning with bidirectional sniffing.
+ The empty "target" pair `//` means "everything else" — you can MITM whole subnets too.

2. **Attack whole subnet instead of one host, forcing a specific interface:**
```bash
$ sudo ettercap -T -i eth0 -M arp:remote // //
```

3. **Sniff passively without poisoning anything:**
```bash
$ sudo ettercap -T -i eth0 -q
```

4. **Show available plugins:**
```bash
$ sudo ettercap -T -P list
```
+ Common plugins: `chk_poison` (verify MITM worked), `dns_spoof`, `isolator`, `fw_kill`.

5. **Load a filter script to modify traffic in-flight (e.g. replace HTTP content):**
```bash
$ sudo ettercap -T -M arp:remote -F etter.filter /192.168.1.50// /192.168.1.1//
```
+ Filters are compiled with `etterfilter etter.filter -o etter.filter.ecp`.

6. **Launch the GTK GUI instead:**
```bash
$ sudo ettercap -G
```

## Options
+ `-T` — text mode interface; `-G` — GTK; `-C` — curses.
+ `-M METHOD:ARGS` — MITM method (`arp:remote`, `arp:oneway`, `dhcp`, `port`, `ndp`).
+ `-i IFACE` — capture/inject interface.
+ `-P plugin` — run a plugin; `-F filter` — apply a compiled content filter.
+ `-q` — quiet, suppress packet logging.

## Notes
+ Before poisoning, confirm forwarding: `sudo sysctl -w net.ipv4.ip_forward=1` (ettercap warns you if not).
+ Use `/192.168.1.50/80/` to narrow to port 80 on that host — helps keep noise down.
+ Install on Kali: `apt install ettercap-graphical` or `apt install ettercap-text-only`.
+ Arch: `pacman -S ettercap` (or `yay -S ettercap-git` for dev builds).
+ ARP poisoning is loud on managed switches with dynamic ARP inspection — expect to get caught on hardened LANs.
+ For SSL stripping behaviour, chain ettercap with a filter or a dedicated stripper — `-t tcp` only filters host discovery by protocol.
