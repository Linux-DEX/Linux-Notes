# Introduction
+ Parsero is a Python tool that reads a site's robots.txt and cross-references it with Bing's index.
+ It shows which disallowed paths in robots.txt are already indexed by Bing, plus subdomains of the target host.
+ The idea: site owners block paths they don't want indexed, so anything indexed from that list is a quick recon hit.

# Commands
1. **Check a domain's indexed disallowed paths:**
```bash
$ parsero -u example.com
```

2. **Print only the "indexed" (positive) results:**
```bash
$ parsero -u example.com -o
```

3. **Verbose output:**
```bash
$ parsero -u example.com -v
```

# Options
+ *-u <domain>* : target domain to check.
+ *-o*          : show only URLs indexed by Bing (filter out "not indexed" lines).
+ *-v*          : verbose output with per-request detail.

## Notes
+ On Kali: `apt install parsero`.
+ On Arch: `yay -S parsero` (AUR) — a small Python script; fetching Bing results can break when the search engine changes markup.
+ For planning deeper scans, take the confirmed-output (subdomain list) and feed it into `security/web/gospider.md` or `security/web/feroxbuster.md`.
+ A robots.txt entry alone isn't sensitive — the finding is the search-indexed URL, not the rule itself.
