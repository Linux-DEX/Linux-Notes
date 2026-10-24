# Introduction

+ EmailHarvester harvests e-mail addresses tied to a domain from public search engines (Google, Bing, Yahoo, Ask, Baidu)
+ Purely passive OSINT: it reads indexed pages, no contact with the target itself
+ Useful to build lists for phishing simulation tests, password sprays or simply mapping a company's mail branding

# Commands

1. **Harvest e-mails for a domain (all engines):**
```bash
$ emailharvester -d example.com -e
```
+ `-d` picks the domain, `-e` runs the gathering

2. **Restrict to one search engine:**
```bash
$ emailharvester -d example.com -e google
```

3. **Write results to a file:**
```bash
$ emailharvester -d example.com -e -s emails.txt
```

# Notes

+ Kali: `apt install emailharvester`
+ Arch: `yay -S emailharvester` (AUR)
+ Search engines rewrite their layouts often — if it returns nothing, update the tool from its repo or try a different `-e` engine
+ Heavy scraping triggers CAPTCHAs; pause between runs or use a rotating proxy
+ Output is a plain list, one address per line — easy to combine with theharvester output for deduplication
