# Introduction
+ feroxbuster is a Rust based content discovery tool that brute-forces directories and files on web servers.
+ It recurses into every directory it finds by default and can pull extra links out of responses as it scans.
+ Ships as a fast single binary with banner-friendly output and easy rate controls.

# Commands
1. **Basic scan of a target:**
```bash
$ feroxbuster -u http://target.com -w /usr/share/wordlists/dirb/common.txt
```

2. **Limit recursion depth with =--depth=:**
```bash
$ feroxbuster -u http://target.com -w common.txt --depth 2
```

3. **Set parallelism with =--threads= and extensions with =--extensions=:**
```bash
$ feroxbuster -u http://target.com -w common.txt --threads 50 --extensions php,txt,html
```

4. **Let the tool adapt to the server with =--auto-tune=:**
```bash
$ feroxbuster -u http://target.com -w common.txt --auto-tune
```

+ Use `--auto-bail` alongside it to stop the whole scan if the server starts failing.

5. **Harvest links from responses with =--extract-links=:**
```bash
$ feroxbuster -u http://target.com -w common.txt --extract-links
```

6. **Save the output:**
```bash
$ feroxbuster -u http://target.com -w common.txt -o ferox-results.txt
```

# Options
+ *-u <url>*        : target URL, or a file of URLs/ranges of targets.
+ *-w <file>*       : wordlist to brute-force with.
+ *--depth <n>*     : maximum recursion depth (default 4).
+ *--threads <n>*   : number of concurrent threads.
+ *-x <exts>*       : comma separated extensions to append to every request.
+ *--auto-tune*     : adjust thread count automatically based on server responses.
+ *--extract-links* : parse every response and queue in-scope links found in it.
+ *-o <file>*       : write scan output to a file.

## Notes
+ On Kali: `apt install feroxbuster`.
+ On Arch: `yay -S feroxbuster` (AUR), or build with `cargo install feroxbuster`.
+ Recursion multiplies requests fast — trim `--depth` or add extensions sparingly on big sites.
+ Use `--dont-scan` and `--filter-status` to keep the scan away from paths that only waste time.
+ Non-recursive sister tools include `security/web/gobuster.md` and `security/web/dirb.md`.
