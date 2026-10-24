# Introduction
+ oscanner is an Oracle database enumerator that talks to the TNS listener on port 1521.
+ It fingerprints the listener, brute-guesses common SIDs, and harvests user accounts (including password hashes if allowed) via TNS service requests.
+ Works off built-in SID and user wordlists, so it needs zero credentials upfront — pre-auth recon only.
+ The classic first tool against `1521/tcp oracle-tns` hits during an internal scan.

# Commands
1. **Full verbose scan against an Oracle host:**
```bash
$ oscanner -s 192.168.10.20 -v
```
+ Prints the listener banner, guessed SIDs, and enumerated user accounts in one pass.

2. **Scan with a specific port:**
```bash
$ oscanner -s 192.168.10.20 -P 1521 -v
```
+ Use when Oracle sits on a non-default port behind NAT or a DB firewall.

3. **Point at a different accounts file:**
```bash
$ oscanner -s 192.168.10.20 -f /usr/share/oscanner/accounts.txt -v
```

4. **Save the enumeration output to a file:**
```bash
$ oscanner -s 192.168.10.20 -v -l /tmp/oscanner-results.txt
```

5. **Check what the listener exposes before scanning (tnsping-style):**
```bash
$ tnscmd10g status -p 1521 -h 192.168.10.20
```
+ Confirms a listener is actually reachable before firing usernames at it.

## Options
+ `-s HOST` — target server running the Oracle listener (required).
+ `-P PORT` — listener port, default 1521.
+ `-f FILE` — accounts/user list to try (default ships with the tool).
+ `-v` — verbose output; always use it, default output is nearly useless.
+ `-l FILE` — log results to a file for the report.

## Notes
+ Install on Kali: `apt install oscanner` (it lives in the kali tools repos; very old code, occasionally removed).
+ Arch: rarely packaged — `yay -S oscanner` if in AUR, otherwise run the original Java source or use nmap NSE scripts instead.
+ Modern equivalents: `nmap -sV --script oracle-tns* target` and `tnscmd10g` cover much of the same ground.
+ Common default SIDs to always check: ORCL, XE, ORCL1, XEXDB, PROD, TEST.
+ A "locked" account list or hashed passwords in the output is a great pivot into an offline crack.
