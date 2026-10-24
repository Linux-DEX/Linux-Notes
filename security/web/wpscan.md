# Introduction
+ WPScan is a command-line WordPress vulnerability scanner tailored for black-box testing WordPress sites.
+ It enumerates the WordPress version, installed themes, plugins, user accounts, vulnerable components (via the WPScan database) and tries strong password brute-force attacks against known users.
+ Requires a free registration / API token from wpscan.com for vulnerability data on newer versions.

## Basic Syntax
```bash
$ wpscan [options] --url <target>
```

## Commands
1. **Help command for wpscan:**
```bash
$ wpscan --help
```

2. **Basic scan of a WordPress site:**
```bash
$ wpscan --url http://example.com
```

3. **Scan with API token to get vulnerability data:**
```bash
$ wpscan --url http://example.com --api-token YOUR_TOKEN
```

4. **Aggressive plugin detection (finds plugins not linked in the page):**
```bash
$ wpscan --url http://example.com --enumerate p --plugins-detection aggressive
```

5. **Enumerate users, themes and vulnerable plugins:**
```bash
$ wpscan --url http://example.com --enumerate u,ap,at
```

- enumeration flags: `p` plugins, `t` themes, `u` users; prefix with `a` for "all" (`ap`, `at`).

6. **Password brute-force a single user with a wordlist:**
```bash
$ wpscan --url http://example.com --usernames admin --passwords /usr/share/wordlists/rockyou.txt
```

7. **SSH-style brute force using a username list:**
```bash
$ wpscan --url http://example.com -U users.txt -P rockyou.txt --password-attack xmlrpc
```

- `--password-attack xmlrpc` is usually far faster than `wp-login`.

## Notes
+ Only used for your own site or with written permission — it's an attack tool.
+ Outputs go to a report with `--output /tmp/report.txt`; use `--random-user-agent` to reduce detection.
+ Install on Arch via `yay -S wpscan` (Ruby) or the official `wpscanteam/wpscan` docker image.
