# Introduction
+ nbtscan scans a whole subnet for NetBIOS name (NBT) responses and maps machine names to IPs in seconds.
+ Grabs the NetBIOS name table (name, MAC, type) even when no authentication or SMB reply is possible.
+ Legacy but still the quickest first-recon step against unauthed Windows / Samba boxes.

# Commands
1. **Scan a subnet for NetBIOS names:**
```bash
$ nbtscan 192.168.1.0/24
```

2. **Scan a single host or a range:**
```bash
$ nbtscan 192.168.1.10
$ nbtscan 192.168.1.10-20
```

3. **Output in a machine-friendly format (semicolon separated, no headers):**
```bash
$ nbtscan -s ';' 192.168.1.0/24
```
+ pipe into cut / awk to build a clean IP-name-CSV for reporting.

4. **Read hostnames from a file instead of a range:**
```bash
$ nbtscan -f hosts.txt
```

5. **Verbose output showing the full name table and MAC addresses:**
```bash
$ nbtscan -v -m 192.168.1.0/24
```
+ `-v` prints every entry of the NetBIOS Name Table (workstation, server, messenger… types).

## Options
+ *-r*       : force-open the standard NetBIOS port (137/UDP) on unresponsive hosts.
+ *-f file*  : read targets from a file.
+ *-s delim* : specify a single delimiter (semicolon, space) for scripting.
+ *-v*       : verbose — show full name tables and record types.
+ *-m*       : include the MAC address in the line-by-line output.
+ *-t sec*   : response timeout in seconds (lower it for big subnets).

## Notes
+ On Kali: `apt install nbtscan`.
+ On Arch: install via AUR (`yay -S nbtscan`); the exact package name varies — "install via AUR" if a name has changed.
+ UDP 137 must be reachable; firewalls / /etc/nsswitch `wins` settings can block it.
+ For richer detail (SMB dialect, username) pair with `enum4linux` or `responder -A`.
+ Same goal on modern networks: `nmap -sU -p137 --script nbstat.nse <target>` gives per-host name tables from nmap itself.
