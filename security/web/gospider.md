# Introduction
+ GoSpider is a fast command line web crawler written in Go.
+ It grabs URLs from a target site's HTML source, JavaScript files, robots.txt and sitemap.xml, then combines them in one list.
+ Good for quietly scraping a lot of links (searching for admin panels, backups, endpoints and interesting file paths).

# Commands
1. **Crawl a site two levels deep:**
```bash
$ gospider -s http://target.com -d 2
```

2. **Increase concurrency with =-c=:**
```bash
$ gospider -s http://target.com -d 2 -c 20
```

3. **Crawl multiple URLs/sites from a file:**
```bash
$ gospider -S sites.txt -d 3
```

4. **Parse JavaScript files for extra links/API endpoints with =--js=:**
```bash
$ gospider -s http://target.com -d 2 --js
```

5. **Save all results into an output directory with =-o=:**
```bash
$ gospider -s http://target.com -d 2 -o ~/scans/gospider
```

# Options
+ *-s <url>*  : scan a single target URL.
+ *-S <file>* : target file with one URL per line.
+ *-d <n>*    : crawl depth (default 1; set higher to dig further).
+ *-c <n>*    : concurrency (number of parallel workers).
+ *-o <dir>*  : output directory for the crawled results.
+ *--js*      : also parse (and save) JavaScript files for hidden URLs.
+ *--user-agent <a>* : custom User-Agent.

## Notes
+ On Kali: `apt install gospider` (or `go install github.com/jaeles-project/gospider@latest`).
+ On Arch: `yay -S gospider` (AUR) or the go install command above.
+ GoSpider's output is one URL-per-line, so it's easy to pipe into other tools like `security/web/nuclei.md` or `httpx`.
+ `--js` often finds API endpoints a plain crawl misses — worth a dedicated pass.
+ Depth multiplies requests fast; keep `-d` low for untrusted or fragile sites.
