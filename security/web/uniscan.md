# Introduction
+ uniscan is a Perl LWP based web scanner for directory/file enumeration and simple vulnerability tests.
+ It enumerates files and directories, then runs static and dynamic checks (SQLi, XSS, RFI, webshell, command injection).
+ Composition-style flag letters (`-qweds`) pick which modules run; the letters map one-to-one to checks.

# Commands
1. **Scan all modules against a target:**
```bash
$ uniscan -u http://target.com -qweds
```

2. **Only check directories with =-q=:**
```bash
$ uniscan -u http://target.com -q
```

3. **Only check files with =-w=:**
```bash
$ uniscan -u http://target.com -w
```

4. **Run the dynamic test suite with =-d=:**
```bash
$ uniscan -u http://target.com -d
```

5. **Run only the static checks with =-s=:**
```bash
$ uniscan -u http://target.com -s
```

6. **Run against a list of URLs from a file:**
```bash
$ uniscan -f urls.txt -qweds
```

# Options
+ *-u <url>*   : target URL.
+ *-f <file>*  : file with multiple target URLs.
+ *-q*         : enable directory checks.
+ *-w*         : enable file checks.
+ *-e*         : enable information gathering (robots.txt, sitemap.xml and related metadata).
+ *-d*         : enable dynamic tests (injection style vulnerabilities).
+ *-s*         : enable static tests (source/backup file style checks).

## Notes
+ On Kali: `apt install uniscan`.
+ On Arch: `yay -S uniscan` (AUR); it's Perl-based, so LWP and friends need to be present.
+ The `-qweds` string is a mask of letters: q=directory, w=file, e=info gathering, d=dynamic, s=static — stack them in any order you want.
+ Output is plain text and, unlike modern scanners, relies on many HTTP requests; results are prone to false positives, so verify manually.
+ Prefer newer tools like `security/web/feroxbuster.md` or `security/web/nuclei.md` for most real engagements.
