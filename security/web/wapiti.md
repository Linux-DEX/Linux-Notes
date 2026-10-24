# Introduction
+ Wapiti is a black box web application vulnerability scanner written in Python.
+ It crawls a site, then audits it for XSS, SQL injection, SSRF, file disclosure, command execution and more.
+ Module based design: you can run precisely the checks you want, or the complete set.

# Commands
1. **Run a full scan of a target:**
```bash
$ wapiti -u http://target.com
```

2. **Pick verbosity with =-v=:**
```bash
$ wapiti -u http://target.com -v 2
```

+ `-v 0` quiet, `-v 1` normal, `-v 2` shows every request as it happens.

3. **Choose audit modules with =-m=:**
```bash
$ wapiti -u http://target.com -m xss,sql,ssrf
```

+ Module names include xss, sql, ssrf, file, exec, xxe, backup, brute and more.
+ `-m all` (default) runs the whole suite.

4. **Choose the report format with =-f=:**
```bash
$ wapiti -u http://target.com -f html -o report/
```

+ `-f` takes a format like `html`, `json`, or `txt`; `-o` sets the report folder.

5. **Rescan from scratch with =--flush-session=:**
```bash
$ wapiti -u http://target.com --flush-session
```

# Options
+ *-u <url>*          : base URL of the target to scan.
+ *-v <level>*        : verbosity (0 = quiet, 2 = full request dump).
+ *-m <modules>*      : comma separated audit modules, or `all`.
+ *-f <format>*       : output format of the final report (html/json/txt).
+ *-o <dir>*          : output folder for the report.
+ *--flush-session*   : delete the stored crawl/attack session and start fresh.
+ *--scope <s>*      : crawl scope (page, folder or domain).

## Notes
+ On Kali: `apt install wapiti`.
+ On Arch: `yay -S wapiti` (AUR) or `pipx install wapiti`.
+ Sessions are cached between runs — use `--flush-session` when the target changed or the crawl looks stale.
+ Scope it to a folder (`--scope folder`) so test sites don't pull unrelated domains into the crawl.
+ For a comparable classic scanner see `security/web/nikto.md`; for template-driven checks see `security/web/nuclei.md`.
