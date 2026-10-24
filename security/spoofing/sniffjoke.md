# Introduction
+ sniffjoke injects "deceitful" packets into a running TCP stream to confuse eavesdroppers.
+ The legit stream keeps working for the real endpoints, but passive sniffers see corrupted/reordered traffic.
+ A defensive/offensive privacy tool from 2009 by a blackhat-era author — fun concept, niche today.
+ Attacks the assumption that a passive sniffer sees the same stream the endpoints see.

# Commands
1. **Start sniffjoke on an interface (runs as a daemon):**
```bash
$ sudo sniffjoke --interface eth0 start
```

2. **Check the service status / see what it is doing:**
```bash
$ sudo sniffjoke --interface eth0 status
```

3. **Commit traffic sessions to the injection engine (tell it which connections to protect):**
```bash
$ sniffjoke-autotune eth0
```
+ The autotune tool probes which injection tecniche (techniques) work with a given target/IP pair.

4. **Stop the daemon:**
```bash
$ sudo sniffjoke --interface eth0 stop
```

5. **Run in a foreground/test mode with verbose logging:**
```bash
$ sudo sniffjoke --interface eth0 --debug start
```

6. **Query the man page for the full set of options:**
```bash
$ man sniffjoke
```

## Options
+ `--interface IFACE` — network devices between which the service operates.
+ `start` / `stop` / `status` — lifecycle commands of the sniffjoke service.
+ `--debug` — verbose logging for troubleshooting which packets get injected.
+ `--plugin FILE` — load a specific injection plugin.
+ User-side config lives in `~/.sniffjoke/` with per-target technique lists.

## Notes
+ Install on Kali: historical package — check `apt search sniffjoke`; not always present in current Kali releases.
+ Arch: build from source (git clone of the upstream tarball) or `yay -S sniffjoke` if packaged.
+ Very old (2009-era) code — expect build quirks against modern kernels/toolchains.
+ Writes into the same socketstream the userspace app is using, so both sides of the connection must cooperate.
+ Conceptually unique: read the README at https://www.delirandom.net/sniffjoke for the threat model details.
