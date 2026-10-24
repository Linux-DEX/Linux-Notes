# Introduction
+ enum4linux enumerates Windows / Samba hosts through SAMBA & NetBIOS — users, shares, groups, password policy, and OS info without any exploit.
+ Wraps the classic tools (smbclient, rpcclient, nmblookup) into one verbose all-in-one run.
+ Oldie but a staple; enum4linux-ng is the actively maintained Python rewrite.

# Commands
1. **Full enumeration in one go:**
```bash
$ enum4linux -a 192.168.1.10
```

2. **Enumerate users and groups only:**
```bash
$ enum4linux -U 192.168.1.10
$ enum4linux -G 192.168.1.10
```

3. **List shares and get the workgroup / domain info:**
```bash
$ enum4linux -S 192.168.1.10
$ enum4linux -o 192.168.1.10
```

4. **Ride a stale / valid credential set for deeper probing:**
```bash
$ enum4linux -u user -p 'Passw0rd!' -a 192.168.1.10
```

5. **Filter verbose output, and use RID cycling for user enumeration:**
```bash
$ enum4linux -v -R 192.168.1.10
```

6. **enum4linux-ng — the maintained rewrite, much the same flags:**
```bash
$ enum4linux-ng -A 192.168.1.10
```
+ `-A` is the "all of it" mode, with JSON output via `-oJ out.json` for later scripting.

## Options
+ *-a*        : do all the enum4linux probes at once (uses -U -S -G shares plus more).
+ *-U*        : user list.
+ *-S*        : share list.
+ *-G*        : group list.
+ *-o*        : OS information.
+ *-R*        : RID cycling to brute-force SIDs / usernames.
+ *-u / -p*   : username / password for authenticated probing.
+ *-w*        : specify a workgroup instead of auto-detection.
+ *-v*        : verbose output of every underlying smbclient / rpcclient call.

## Notes
+ On Kali: `apt install enum4linux` is standalone (it's a perl script — needs samba tools installed).
+ On Arch: install via AUR (`yay -S enum4linux`); enum4linux-ng installs with `pip install enum4linux-ng`.
+ Always start with the anonymous run — null sessions still leak plenty on misconfigured Samba.
+ Include `-o` to fingerprint the exact OS / workgroup; good report fodder.
+ If everything is closed, try `enum4linux-ng -A --creds user:pass` or pivot to nmap `smb-enum-*` scripts.
