# Introduction

+ Pompem is a Python exploit finder that queries Exploit-DB, Metasploit, and Exploit databases including GitHub in one shot.
+ Saves manually grepping searchsploit mvgh websites when auditing a service of a known CVE.
+ Return entries include title, exploit-db ID, and an exploit/file reference.
+ A classic Kali pentest-adjacent tool - small and quick, written in Python 2/3 variants over the years.

# Commands

1. **Search for exploits related to a keyword:**
```bash
$ pompem -s "apache log4j"
$ pompem -s "tenda"
```

2. **Search by CVE and filter:**
```bash
$ pompem -s "wordpress plugin" --filter-year 2023
```
+ Alter the search term carefully: broad words return thousands of rows.

3. **Export results to a file:**
```bash
$ pompem -s "apache log4j" --txt out.txt
$ pompem -s "apache log4j" --html out.html
```

4. **Get help covering all options:**
```bash
$ pompem --help
```

## Options

+ `-s <term>`: search keyword or CVE string.
+ `--txt <file>` / `--html <file>`: write output as text or an HTML page.
+ `--get-exploit <id>`: dump the actual exploit text for a matched entry.

## Notes

+ Install on Kali: `apt install pompem` (script typically lives in /usr/share/pompem).
+ Install on Arch: `yay -S pompem` AUR, or clone the repo and run `python3 pompem.py`.
+ Needs internet: it queries public repositories live at runtime - no local mirror.
+ `searchsploit` still beats it locally because of the offline `exploitdb` package; pompem shines for quick CVE pivoting across DBs.
+ Confirm any exploit before running: low-quality entries in public DBs are common.
