# Introduction
+ darkstat is a tiny, self-contained network statistics gatherer that runs as a daemon.
+ It passively sniffs traffic, builds per-host/protocol/port tallies, and serves a web UI on port 667.
+ No configuration files required — point it at an interface and open your browser.
+ Great for quick "who is using my bandwidth?" answers without installing poll/snmp infra.

# Commands
1. **Start darkstat on an interface:**
```bash
$ sudo darkstat -i eth0
```
+ It daemonizes automatically; web UI appears at http://localhost:667/.

2. **Run in the foreground with verbose output (handy in a tmux pane):**
```bash
$ sudo darkstat -i eth0 --no-daemon -v
```

3. **Bind the web UI to a specific address/port so other hosts can view it:**
```bash
$ sudo darkstat -i eth0 -b 192.168.1.20 -p 667
```

4. **Filter what it counts with a BPF expression — e.g. ignore your own admin traffic:**
```bash
$ sudo darkstat -i eth0 -f "not port 22"
```

5. **Save live traffic to a file for later analysis or restarts:**
```bash
$ sudo darkstat -i eth0 --import pcap:capture.pcap --export pcap:capture.pcap
```

6. **Stop a running darkstat gracefully (it watches for run/stop control file):**
```bash
$ sudo touch /run/darkstat.eth0.pid && sudo kill $(cat /run/darkstat.eth0.pid)
```
+ Or simply `sudo pkill darkstat` if you do not care about clean shutdown.

## Options
+ `-i IFACE` — capture interface.
+ `-b ADDR` — bind the web UI to an address other than loopback.
+ `-p PORT` — custom web UI port (default 667).
+ `-f FILTER` — BPF capture filter string.
+ `-l SUBNET` — treat a local network specially (e.g. `-l 192.168.1.0/24`).
+ `--no-daemon` — stay in the foreground; `--no-dns` — skip reverse DNS lookups (faster start).

## Notes
+ Install on Kali: `apt install darkstat`.
+ Arch: `pacman -S darkstat`, or `yay -S darkstat` if only in AUR for your branch.
+ Browse http://127.0.0.1:667/ — the graphs page updates in real time as flows happen.
+ Resolves hostnames slowly at first; `-n/--no-dns` speeds it up in lab environments.
+ Low overhead by design, but it does keep in-memory counters — restart daily for very long-running feeds.
