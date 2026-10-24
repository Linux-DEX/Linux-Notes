# Introduction

+ assetfinder (by tomnomnom) hunts for subdomains and related domains of a target using freely available public sources — Certificate Transparency logs (crt.sh), archives (archive.today) and other aggregator feeds
+ Entirely passive: it never queries the target's own DNS servers, so it is silent, fast and safe to run early
+ Tiny Go binary, single purpose, trivial to pipe into massdns/httpx or a recon script

# Commands

1. **Find all assets related to a domain:**
```bash
$ assetfinder example.com
```

2. **Only subdomains of the given domain (the usual recon use):**
```bash
$ assetfinder --subs-only example.com
```

3. **Pipe results straight into subdomain-resolution:**
```bash
$ assetfinder --subs-only example.com | sort -u | massdns -r resolvers.txt -t A -o S -w resolved.txt
```

# Options

+ `--subs-only` — limit output to subdomains of the target domain

# Notes

+ Install: `go install github.com/tomnomnom/assetfinder@latest`
+ Arch: `yay -S assetfinder` (AUR); Kali may not package it — the Go install works everywhere
+ Output is plain stdout, one domain per line — ideal for pipelines
+ Its sources are limited compared to subfinder/amass; combine all three and dedupe with `sort -u`
+ crt.sh may throttle under load: rerun after a pause if the first pass comes back thin
