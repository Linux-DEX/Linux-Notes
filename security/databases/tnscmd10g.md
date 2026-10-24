# Introduction
+ tnscmd10g speaks raw TNS protocol to Oracle 10g-era TNS Listeners (default port 1521).
+ It issues low-level listener commands — status, version, ping — that leak version, hostname, instance names and config.
+ Historically used with the infamous monster buffer overflow (CVE-2001-0579-era SGA exploit) against unpatched 9i/10g listeners.
+ First-recon tool for Oracle: run it before user/SID guessing to map what you're facing.

# Commands
1. **Get the listener status (most informative command):**
```bash
$ tnscmd10g status -p 1521 -h 192.168.10.20
```
+ Dumps raw TNS response: version, services, SIDs, host OS, etc.

2. **Fingerprint the listener version only:**
```bash
$ tnscmd10g version -p 1521 -h 192.168.10.20
```

3. **Quick liveness check (tnsping equivalent):**
```bash
$ tnscmd10g ping -p 1521 -h 192.168.10.20
```
+ Fastest way to confirm a listener is alive without tripping big requests.

4. **Enumerate services registered with the listener:**
```bash
$ tnscmd10g services -p 1521 -h 192.168.10.20
```

5. **Change the connect timeout for flaky WAN targets:**
```bash
$ tnscmd10g status -p 1521 -h 192.168.10.20 --connectwait 10
```

6. **Grab the raw output as undecoded hex for debugging:**
```bash
$ tnscmd10g status -p 1521 -h 192.168.10.20 --raw
```

## Options
+ `-h HOST` — target hostname or IP of the listener (required).
+ `-p PORT` — listener port, default 1521.
+ `--connectwait SECONDS` — connection timeout (default 5s) before giving up.
+ `--raw` — skip TNS header processing, print the response buffer as-is.
+ `-d LEVEL` — debugging verbosity from 1 to 8 for protocol troubleshooting.

## Notes
+ Install on Kali: `apt install tnscmd10g` (in kali-tools-database metapackage group).
+ Arch: not packaged — clone https://github.com/zenhax/tnscmd (or the pentestmonkey original) and run as a Python 2/3 script, or use `nmap --script oracle-tns-version`.
+ TNS command set that matters: status, version, ping, services, save_config, stop.
+ Listeners with no password set can be *stopped publicly* — equivalent to dropping the DB off the network; it's often a finding by itself.
+ Modern Oracle (11g+) requires admin restriction purposes; status still works but is filtered — pair with odat for full enumeration.
