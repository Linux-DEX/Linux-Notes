# Introduction
+ cisco-ocs is a small scanner that sweeps an IP range for Cisco routers and tries a preset list of default credentials (Cisco MIB / factory passwords).
+ When it finds a match it grabs the running config over Telnet/SNMP and reports back the juicy lines — enable password, ACLs, SNMP string.
+ It is the "someone never changed the defaults" checker: fast, dumb, and surprisingly effective on forgotten lab equipment.
+ Distinct from cisco-torch (which only fingerprints) — this one actually attempts logins.

# Commands
1. **Sweep a whole subnet for default-password Cisco gear:**
```bash
$ cisco-ocs 192.168.0.0/24
```
+ Prints devices found, credential hit/miss, and (on success) the config it pulled.

2. **Known preset-mode shorthand from the source (all creds auto-tried):**
```bash
$ cisco-ocs 192.168.0.0/24 2>/dev/null | tee ocs-run.txt
```
+ Redirect the chatter so only real findings show in the log.

3. **Identify Cisco devices first so the sweep is targeted:**
```bash
$ cisco-torch -A 192.168.0.0/24
```

4. **Pull the config yourself after OCS gives community/partials:**
```bash
$ copy-router-config.pl 192.168.0.10 public
```
+ copy-router-config re-uses the SNMP string OCS recovered.

5. **Write the enable-password recovery straight into a creds list:**
```bash
$ cisco-ocs 192.168.0.0/24 | grep -i "enable password" | tee found-enable.txt
```

## Options
+ Simplistic CLI: `cisco-ocs <IP or CIDR> [port]` — output and behavior are fixated on Telnet 23 plus SNMP.
+ Cancels/forks per host: expects to hit many routers quickly; time out is internal, no tunable.
+ The magic "presets" are hardcoded — check the C source for the exact default username/password list.

## Notes
+ Install on Kali: `apt install cisco-ocs` (Tiny C tool, tiny footprint; built with gcc on install).
+ Arch: generally not packaged — pull the source from old exploit-db/Kali git archives and `gcc -o cisco-ocs cisco-ocs.c`.
+ Only useful pre-"hardening culture": modern networks block Telnet and rotate SNMP strings, but it still crushes homelab/prosumer boxes.
+ Feedback loop: sweep with torch → narrow IP list → cisco-ocs login attempts → copy config → go through enable password offline.
+ Legality reminder: it attempts real logins; ensure you own the sweep target or are in scope before running it.
