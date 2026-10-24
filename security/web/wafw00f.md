# Introduction
+ wafw00f is a Python tool that detects which Web Application Firewall (WAF) sits in front of a site.
+ It fingerprints WAFs by sending benign requests and looking for characteristic signature responses.
+ Knowing the WAF first lets you pick evasions in the rest of your toolset (nikto, sqlmap, wfuzz).

# Commands
1. **Detect the WAF on a target:**
```bash
$ wafw00f https://example.com
```

2. **Run all tests with =-a=:**
```bash
$ wafw00f -a https://example.com
```

+ By default only a few main checks run; `-a` switches on every detector for more conclusive results.

3. **List the WAFs wafw00f knows:**
```bash
$ wafw00f -l
```

4. **Verbose output for debugging with =-v=:**
```bash
$ wafw00f -v https://example.com
```

5. **Scan many hosts from a file:**
```bash
$ wafw00f -i urls.txt -o results.json
```

# Options
+ *-a*          : test against every known WAF detection rule.
+ *-l*          : list all supported/fingerprinted WAF products.
+ *-v*          : verbose output showing each probe sent.
+ *-i <file>*   : input file of hosts to test.
+ *-o <file>*   : write results to a file (CSV/JSON) instead of stdout.
+ *--headers*   : extra HTTP headers to send with each request.

## Notes
+ On Kali: `apt install wafw00f`.
+ On Arch: `yay -S wafw00f` (AUR) or `pipx install wafw00f`.
+ Run it first per target — the output directly shapes which payloads and flags to use elsewhere.
+ `Not detected` doesn't prove there's no WAF; try `-a`, a CDN IP, or check for generic 403/406 style blocks.
+ WAF detection pairs well after enumeration with `security/web/whatweb.md` for a quick target profile.
