# Introduction
+ OWASP JoomScan is a vulnerability scanner dedicated to Joomla CMS installations.
+ It fingerprints the Joomla version, enumerates components, and checks them against a database of known vulnerabilities.
+ It also flags misconfigurations, common backup/log files, and detects firewalls in front of the site.
+ Reports are written in both text and HTML format.

# Commands
1. **Scan a Joomla site:**
```bash
$ joomscan -u http://target.com
```

2. **Enumerate installed components with =-ec= (enumerate-components):**
```bash
$ joomscan -u http://target.com -ec
```

+ Components often carry their own CVEs, so this widens the attack surface map.

3. **Use a random User-Agent with =-r=:**
```bash
$ joomscan -u http://target.com -r
```

4. **Send a session cookie with =--cookie=:**
```bash
$ joomscan -u http://target.com --cookie "session=demo"
```

5. **Update the vulnerability database with =--update=:**
```bash
$ joomscan --update
```

6. **Set a request timeout:**
```bash
$ joomscan -u http://target.com --timeout 20
```

# Options
+ *-u <url>*     : URL of the Joomla target to scan.
+ *-ec*          : try to enumerate installed components.
+ *-r*           : use a random User-Agent.
+ *-a <agent>*   : send a specific User-Agent string.
+ *--cookie <s>* : set a cookie string for every request.
+ *--timeout <t>*: set the request timeout.
+ *--update*     : update joomscan and its vulnerability database.

## Notes
+ On Kali: `apt install joomscan`.
+ On Arch: `yay -S joomscan` (AUR); it's a Perl script with few dependencies, and a Dockerfile exists in the repo.
+ Run `--update` first so new component CVEs are included in the scan.
+ Reports land in the tool's `reports/` directory (`.txt` and `.html`).
+ Pair with generic scanners — `security/web/nikto.md` or `security/web/nuclei.md` — for things outside the Joomla CVE list.
