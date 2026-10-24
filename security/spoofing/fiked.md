# Introduction
+ fiked is a fake SSH daemon — a MITM trap for SSHv1 and SSHv2 known-hosts weaknesses.
+ It impersonates a real SSH server and harvests credentials typed by victims.
+ Attacks the era of SSHv1 and SSHv2 known-hosts handling, which largely has been fixed in clients — largely historical now.
+ A good lab teaching tool for understanding SSH trust chains and strict-host-key-checking.

# Commands
1. **Run a fake SSH server using an existing host key:**
```bash
$ fiked -g -k /path/host_key
```
+ `-k` points at the host key file it will serve; `-g` runs the "gather" (credential capture) mode.

2. **Define the fake daemon's identity — banner/name of the system you spoof:**
```bash
$ fiked -g -k /path/host_key -u "OpenSSH_4.7p1 Debian"
```
+ The `-u` string is what prints as the server version banner to clients.

3. **Listen on a custom port on a specific interface:**
```bash
$ fiked -g -k /path/host_key -p 22
```

4. **Log captured credentials to a file:**
```bash
$ fiked -g -k /path/host_key -l /tmp/creds.log
```

## Options
+ `-k HOSTKEY` — path to the SSH host key to serve (RSA/DSA format).
+ `-g` — gather mode: capture auth attempts to logs/stdout.
+ `-u NAME` — spoofed server banner string.
+ `-p PORT` — listen port (defaults to 22).
+ `-l FILE` — append captured credentials to a file.
+ `-a ADDR` — bind a specific address.

## Notes
+ Install on Kali: try `apt search fiked` — the package is in historical Kali repos; new Kali versions may have dropped it.
+ Arch: not packaged — build from source or `yay -S fiked(-git)` if available.
+ Requires an SSH host key: create one with `ssh-keygen -t rsa -b 1024 -f host_key` if you do not have one.
+ Realistically modern SSH clients will flag host-key mismatches — this tool assumes old/loosely-configured clients.
+ Better documented MITM alternatives today: custom SSH honeypots (cowrie) or generic SOCKS/SSL MITMs.
