# Introduction
+ Nuclei is a fast template based vulnerability scanner from ProjectDiscovery.
+ It runs community templates (`nuclei-templates`) against URLs to find CVEs, misconfigurations and exposed panels.
+ Templates are YAML files, so you can filter by severity or write your own checks.

# Commands
1. **Scan a single target:**
```bash
$ nuclei -u http://target.com -t ~/nuclei-templates/
```

2. **Update the template set:**
```bash
$ nuclei -update-templates
```

+ Templates land in `~/nuclei-templates/` and are updated as a git pull afterwards.

3. **Scan many targets with =-l= (list):**
```bash
$ nuclei -l urls.txt
```

4. **Filter by severity and tags:**
```bash
$ nuclei -u http://target.com -severity critical,high
$ nuclei -u http://target.com -tags cve,panel
```

5. **Rate limit with =-rl= and save results:**
```bash
$ nuclei -u http://target.com -rl 50 -o findings.txt
```

# Options
+ *-u <url>*       : scan a single target URL.
+ *-l <file>*      : file with one URL per line to scan.
+ *-t <path>*      : template file or directory to run.
+ *-severity <ss>* : only run templates of these severities (info to critical).
+ *-tags <t>*      : only run templates tagged with these values.
+ *-rl <n>*        : maximum requests per second across the scan.
+ *-o <file>*      : write findings to a file.
+ *-update-templates* : fetch/refresh the official template repository.

## Notes
+ On Kali: `apt install nuclei` (and `go install` works everywhere).
+ On Arch: `pacman -S nuclei` (or `yay -S nuclei` if it's not in the repos).
+ Always run `nuclei -update-templates` after a fresh install — templates change daily.
+ Combine with a crawler (`security/web/gospider.md`) or subdomain enum to build a target list for `-l`.
+ `-rl` plus `-c` (concurrency) keeps scans from crushing a fragile target.
