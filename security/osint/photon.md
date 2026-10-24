# Introduction

+ Photon is a fast Python web crawler focused on OSINT extraction rather than whole-site mirroring
+ It pulls endpoints/URLs, e-mails, social accounts, PDF/DOC metadata (TIFF), JavaScript files, secrets and API keys from a target
+ Supports multi-threading, depth control and a `--clone` mode that saves the crawled pages locally for offline review

# Commands

1. **Basic crawl with depth and threads:**
```bash
$ photon -u https://example.com -l 2 -t 8
```
+ `-l` crawl depth, `-t` thread count

2. **Crawl and mirror the site for offline analysis:**
```bash
$ photon -u https://example.com -l 2 -t 8 --clone
```

3. **Only extract a specific data type from results:**
```bash
$ photon -u https://example.com -l 1 -t 8 --only-urls
```

4. **Resume / read a previous crawl:**
```bash
$ photon -u https://example.com -lo
```

# Options

+ `-u` — target URL (required)
+ `-l` — maximum crawl depth
+ `-t` — number of threads used during crawl
+ `--clone` — clone/save the successfully crawled webpages
+ `--only-urls` — only extract URLs
+ `--dns` — output DNS data of subdomains? (use `--export` to save as JSON)  — keep comment short
+ `--export` — print/export results in JSON

# Notes

+ Kali: `apt install photon`
+ Arch: clone from GitHub, `pip install -r requirements.txt`, then `./photon.py`
+ Depth of 2–3 is enough for most sites; crawling deep/admin panels can be slow and noisy — mind the target's terms
+ Output folders hide the interesting bits: check `.txt` files for e-mails and `--clone` saves in the export dir
+ Works well chained: photon URL findings → ffuf/nucleus scans
