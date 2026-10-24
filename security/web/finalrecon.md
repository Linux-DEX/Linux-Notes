# Introduction
+ finalRecon is an all-in-one automated OSINT and web recon script.
+ In one run it collects open ports, subdomains, DNS records, WAF/CMS info, WHOIS/SSL certificate details and directory enumeration results.
+ Everything gets saved into a markdown/text report with per-module verbosity controls.

# Commands
1. **Run the complete recon suite against a target:**
```bash
$ finalrecon --url http://target.com --full
```

2. **Fetch DNS records for the target:**
```bash
$ finalrecon --url http://target.com --dns
```

3. **Enumerate subdomains with =--sub=:**
```bash
$ finalrecon --url http://target.com --sub
```

4. **Only check directory enumeration with =--dir=:**
```bash
$ finalrecon --url http://target.com --dir
```

5. **Trace the target through Tor with =--ps= disabled/silent mode:**
```bash
$ finalrecon --url http://target.com --full --silent
```

+ `--silent` keeps the terminal output minimal — same modules, less noise.

6. **Scripted speed control:**
```bash
$ finalrecon --url http://target.com --full --timeout 10
```

# Options
+ *--url <u>*   : the target URL (required).
+ *--full*      : run every enabled recon module at once.
+ *--dns*       : DNS module only.
+ *--sub*       : subdomain enumeration only.
+ *--dir*       : directory brute-force/buster module only.
+ *--ps*        : port scan module only.
+ *--silent*    : suppress most terminal noise, keep the report output.
+ *--timeout <s>* : network timeout in seconds per request.

## Notes
+ On Kali: `apt install finalrecon` (or `git clone` + `pipx install -e` from the repo).
+ On Arch: `yay -S finalrecon` (AUR); it's Python with a handful of module dependencies.
+ `--full` is heavy on large sites — narrow to a single module (`--sub`, `--dir`) for targeted passes.
+ Many modules rely on third party APIs without live keys, so check the tool's own key config file before the first run.
+ Use its results to seed other tools: subdomains -> `security/web/subjack.md`, URLs -> `security/web/arjun.md`.
