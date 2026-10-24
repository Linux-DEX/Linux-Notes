# Introduction

- **apache-users** enumerates user directories on Apache by probing `/~username` URLs and checking valid HTTP responses.
- Works where sysadmins enable `mod_userdir` (e.g., shared hosting, university labs) — reveals account names quickly.
- Can enumerate via a 200 OK vs 403/404 fingerprint; returns the list of valid users.

# Commands

1. **Enumerate users with a wordlist:**
```bash
$ apache-users -h host.com -l /usr/share/wordlists/metasploit/unix_users.txt -p 80
```

2. **Run against a specific port (1200-style example):**
```bash
$ apache-users -h 192.168.1.10 -l users.txt -p 1200
```
+ `-p` sets the port to connect to.

3. **Custom path template instead of `/~user/`:**
```bash
$ apache-users -h host.com -l users.txt -p 80 -e "/users/NAME/"
```

4. **Compare against an alternate host (same setup):**
```bash
$ apache-users -h host.com -l users.txt -p 80 -a different-host.com
```

## Options

+ `-h` — target hostname/IP.
+ `-l FILE` — dictionary/list of usernames to test.
+ `-p PORT` — TCP port (default 80).
+ `-e PATH` — custom URL path template; `/~NAME/` is the default.
+ `-a HOST` — extra host to compare responses (anti-false-positive).
+ `-s` — stop after the first finding (first valid user).

## Notes

- Install (Kali): `apt install apache-users` (preinstalled).
- Install (Arch): build from the original source (urbanadventurer repo) — `git clone ... && make && install -m755 apache-users /usr/bin`.
- Only fires when Apache is compiled without disabling mod_userdir (`AllowOverride None`-era configs).
- Invalid config may always return 403; `-a` comparison flag avoids false positives.
- More modern alternative: `dirb`/`feroxbuster` with a `~user` fuzz list.
- Read results alongside `/etc/passwd` leak if the app exposes it — cross-references the same names.
