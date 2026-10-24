# Introduction

+ XSSer is an automated framework to detect and exploit Cross-Site Scripting (XSS) vulnerabilities.
+ It crawls forms/parameters, injects a large payload dictionary, and reports vulnerable vectors.
+ Supports GET/POST injection, automatic crawler, vector encoding/obfuscation, and payload delivery via pre-built vectors.
+ Written in Python; good for quick sweeps of simple web apps.

# Commands

1. **Test a GET parameter manually:**
```bash
$ xsser -u "http://target.com/search.php" -p "q=test"
```
+ `-p` supplies POST data; place the parameter key in the URL itself for GET.

2. **Crawl a target and auto-inject into discovered params:**
```bash
$ xsser --url "http://target.com" -- crawler --depth 3 -c 5 --auto
```

3. **Simple auto scan with default payload checks (classic form):**
```bash
$ xsser -u "http://target.com" -p "search=test" --auto
```

4. **Use a specific filter-bypassing vector:**
```bash
$ xsser -u "http://target.com/search.php" -p "search=XSS" -Fp
```
+ `-Fp` = "final payloads" — tries the built-in bypass payload list against filters.

5. **Launch a reverse-connect vector (DCP — auto payload with connection):**
```bash
$ xsser -u "http://target.com" -p "q=XSS" --Cw --On
```

## Options

+ `-u <url>` — target URL (with `INJECT_HERE` marker optional inside).
+ `-p <data>` — POST payload string; `-g <get>` for GET data.
+ `-c <num>` — number of crawler threads; `--depth <n>` — crawl max depth.
+ `--auto` — enable full-auto: enumerate parameters and try all payloads.
+ `-Fp` — final multi-payload attack (mixed vectors to break weak filters).
+ `-Cw "name=value"` — pass session cookies; `--Ask` prompts before each attack step.

## Notes

+ Always have authorization; XSSer will actively inject payloads into every reachable form.
+ Use `-Fp`/multi-payload mode cautiously on production: it is noisy and may trip WAFs or IDS.
+ Cookie-based sessions: pass `-Cw "sessionid=..."` to test authenticated areas.
+ Kali: `apt install xsser`.
+ Arch: `yay -S xsser` (AUR); alternatively `pip install xsser` from the GitHub repo.
