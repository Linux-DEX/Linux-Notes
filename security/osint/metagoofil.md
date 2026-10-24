# Introduction

+ metagoofil extracts metadata from public documents (pdf, doc, docx, xls, ppt, odt...) published on a target domain
+ It search-engine-scrapes the domain for matching files, downloads a sample, then pulls author names, e-mail addresses, software versions, dates and internal paths from the metadata
+ Great early-recon tool for mapping employees, internal hostnames (e.g. `DC01.corp`) and software versions before any active scanning

# Commands

1. **Search a domain, download and analyze documentation:**
```bash
$ metagoofil -d example.com -t pdf,doc -l 20 -n 5 -o /tmp/out/
```
+ `-d` target domain, `-t` file types, `-l` search result limit, `-n` number of files to download, `-o` output dir

2. **Target Office documents only, keep the biggest sample:**
```bash
$ metagoofil -d example.com -t doc,xls,ppt -l 100 -n 10 -o /tmp/out/
```

3. **Check what a single local file leaks (pair with exiftool):**
```bash
$ exiftool /tmp/out/example.com/found.pdf
```

# Options

+ `-d` — domain to search
+ `-t` — comma-separated file types (pdf, doc, docx, xls, ppt, odp, ods...)
+ `-l` — limit of search results per file type
+ `-n` — limit of files to actually download and analyze
+ `-o` — working/output directory for downloaded files
+ `-v` — verbose output

# Notes

+ Kali: `apt install metagoofil`
+ Arch: `yay -S metagoofil` (AUR); upstream is script-based, you can also clone it and run with `python3` after `pip install`
+ Results depend entirely on the search engine: if a domain blocks indexing, you get nothing — try cached results or other engines
+ Filtered email lists and user names feed nicely into username guesslists (see linkedin2username) or password-spray campaigns
+ Defenders: scrub metadata with `exiftool -all=` or company templates before publishing documents
