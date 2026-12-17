# Introduction

+ WPProbe is a fast WordPress plugin and theme scanner. It is written in Go.
+ It finds installed plugins through the WordPress REST API routes and by parsing the HTML. It also finds active themes from `wp-content/themes/` links and reads their version from `style.css`.
+ It maps the found plugins and themes to known vulnerabilities from the Wordfence and WPScan databases. It uses version ranges to find the vulnerable installations.
+ Scan modes:
  - `stealthy` (default) — low number of requests, high stealth, 5000+ plugins and themes.
  - `bruteforce` — checks plugin folders directly, low stealth, 10k+ plugins.
  - `hybrid` — REST and HTML candidates plus the plugin list, checked by file requests. Maximum coverage, medium stealth.
+ The vulnerability database must be updated first. `wpprobe update-db` fetches a pre-built database from the WPProbe repository (updated about every 2 hours), so no API key is needed.
+ Use it only on WordPress sites that you own, or that you have written permission to test.

# How it works

```
 update-db  --->  local vulnerability database (Wordfence / WPScan CVE data)
                     |
 target URL  --->  wpprobe scan  --->  REST API + HTML discovery  --->  plugin and theme list
                                      (or directory checks in bruteforce mode)      |
                                                                                      v
                                                                version match  --->  known CVEs + severity
```

+ `stealthy` mode queries exposed REST routes such as `?rest_route=/` and matches the discovered routes to known plugin signatures. It avoids a large number of direct file requests.
+ `bruteforce` mode requests plugin folders directly. A `403` confirms the folder exists. A `200` is checked with `readme.txt` to avoid false positives.
+ `hybrid` mode combines both lists and verifies each candidate with a direct plugin file check. Themes are always found from the HTML.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install wpprobe
```

2. **Update the vulnerability database first:**
```bash
$ wpprobe update-db
```
+ To use your own Wordfence API key:
```bash
$ export WORDFENCE_API_KEY="your_key_here"
$ wpprobe update-db
```
+ Without the key, `update-db` still works. It downloads the pre-built database from the WPProbe repository.

3. **Scan one site:**
```bash
$ wpprobe scan -u https://example.com
```

4. **Choose a scan mode:**
```bash
$ wpprobe scan -u https://example.com --mode stealthy
$ wpprobe scan -u https://example.com --mode bruteforce
$ wpprobe scan -u https://example.com --mode hybrid
```

5. **Scan a list of targets with threads:**
```bash
$ wpprobe scan -f targets.txt -t 20
```

6. **Add headers, a proxy, and a rate limit:**
```bash
$ wpprobe scan -u https://example.com --header "User-Agent: CustomAgent" --proxy http://proxy:8080 --rate-limit 10
```

7. **Write the result to a CSV or JSON file:**
```bash
$ wpprobe scan -u https://example.com -o results.csv
$ wpprobe scan -u https://example.com -o results.json
```
+ The CSV columns are: `URL, Plugin, Version, Severity, AuthType, CVEs, CVE Links, CVSS Score, CVSS Vector, Title`.
+ The JSON output is always an array with one object for each target. One file stays valid for one target or many.

8. **Skip the plugin version check:**
```bash
$ wpprobe scan -u https://example.com --no-check-version
```

9. **Search the local vulnerability database:**
```bash
$ wpprobe search --cve CVE-2024-1234
$ wpprobe search --plugin woocommerce
$ wpprobe search --severity critical
$ wpprobe search --auth Unauth
$ wpprobe search --title "SQL Injection" --details
```

10. **Show the database statistics:**
```bash
$ wpprobe list
```

11. **Update the tool:**
```bash
$ wpprobe update
```

12. **Show the help:**
```bash
$ wpprobe -h
$ wpprobe scan -h
```

## Options

+ `-u, --url <url>` — one target URL.
+ `-f, --file <file>` — a file with target URLs.
+ `-t <n>` — number of threads.
+ `--mode <stealthy|bruteforce|hybrid>` — scan mode. The default is `stealthy`.
+ `-o, --output <file.csv|file.json>` — write the result in CSV or JSON.
+ `--header "<Name: value>"` — add a request header.
+ `--proxy <url>` — send requests through this proxy.
+ `--rate-limit <n>` — limit the requests per second.
+ `--no-check-version` — skip the plugin version check.
+ `update-db --api-key <key>` — use this Wordfence API key for the database update.
+ `search` filters: `--cve`, `--plugin`, `--severity`, `--auth`, `--title`, `--details`.
+ `list` — show how many CVEs WPProbe can detect, split by severity.

## Notes

+ Kali: `sudo apt install wpprobe`.
+ Arch: use the AUR package `wpprobe-bin`.
+ Run `wpprobe update-db` before the first scan. A fresh install shows: `Vulnerability database not found. Run: wpprobe update-db`.
+ The scan finds plugins and known CVEs. It does not prove that a vulnerability is exploitable. Confirm each finding with a manual check and a safe proof of concept.
+ A CVE in the database can be old or already patched. Check the version range and the site's response.
+ Use `--rate-limit` and lower threads on a production site. A high request rate can cause a denial of service or a block.
+ The stealthy mode is quieter than brute force, but it is not invisible. The requests appear in the web server logs and in a WAF.
+ For the older general WordPress scanner, see `wpscan.md` in this folder. For general web fuzzing, see `ffuf.md` and `feroxbuster.md`.
