# Introduction
+ dirsearch is a Python command line tool that brute-forces directories and files on a web server.
+ It walks a wordlist, appends extensions, filters responses and can recurse into discovered directories.
+ Written for Kali workflows but runs anywhere Python 3 is available.

# Commands
1. **Basic scan against a target:**
```bash
$ dirsearch -u http://target.com -w /usr/share/wordlists/dirb/common.txt
```

2. **Scan a URL directly with =-e= extensions applied:**
```bash
$ dirsearch -u http://target.com -e php,html,txt,bak
```

3. **Control speed with =-t= (threads):**
```bash
$ dirsearch -u http://target.com -w big.txt -t 50
```

4. **Recurse into found directories with =-r=:**
```bash
$ dirsearch -u http://target.com -w common.txt -r -R 2
```

+ `-r` enables recursion and `-R` sets the maximum recursion depth.

5. **Fake the browser with =--random-agent=:**
```bash
$ dirsearch -u http://target.com -w common.txt --random-agent
```

6. **Save the results with =-o=:**
```bash
$ dirsearch -u http://target.com -w common.txt -o results.txt
```

# Options
+ *-u <url>*        : target URL.
+ *-w <file>*       : wordlist to brute-force with.
+ *-e <exts>*       : comma separated list of extensions to append.
+ *-t <threads>*    : number of concurrent threads.
+ *-r*              : scan subdirectories recursively.
+ *-R <depth>*      : maximum recursion depth.
+ *--random-agent*  : use a random User-Agent for each request.
+ *-o <file>*       : output file for the results.

## Notes
+ On Kali: `apt install dirsearch`.
+ On Arch: `yay -S dirsearch` (AUR) or `pipx install dirsearch`.
+ Extensions from `*` in `-e` combine the wordlist with every extension, which multiplies requests quickly.
+ Combine `--random-agent` with a small `-t` value against well-configured servers to avoid WAF bans.
+ For unfiltered results, pair it with `security/web/gobuster.md` or `security/web/dirb.md`.
