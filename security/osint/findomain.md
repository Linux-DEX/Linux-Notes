# Introduction

+ findomain is renowned for quickly listing subdomains from many passive data sources (CertSpotter, certificate transparency aggregators, URLs APIs, WebScan-style feeds)
+ A single Rust binary that can also resolve to IPs and write results to text, CSV or JSON
+ Designed for scriptable monitoring: supports webhooks, Telegram/Discord notifications and recurring scans

# Commands

1. **Enumerate subdomains of a domain:**
```bash
$ findomain -t example.com
```

2. **Save your found list to a specific file:**
```bash
$ findomain -t example.com -o domain.txt
```

3. **Resolve found subdomains to IP addresses too:**
```bash
$ findomain -t example.com -i -o domain.txt
```

4. **Run against a file of many target domains:**
```bash
$ findomain -f targets.txt -o all-targets.txt
```

# Options

+ `-t / --target` — target domain
+ `-o <file>` — save results (default format text, plain stdout otherwise)
+ `-i / --ip` — resolve each subdomain and include IPs in output
+ `-f / --file-targets` — read multiple targets from a file
+ `-q / --quiet` — suppress banner and only output results

# Notes

+ Kali: `apt install findomain`
+ Arch: `yay -S findomain` (AUR); official prebuilt binaries are on the GitHub releases page
+ Coverage overlap with subfinder/amass is high — run several tools and merge output with `sort -u`
+ Speed and low noise are its trademark: no active brute forcing, purely API/public-data driven
+ Some public APIs throttle anonymous use, so occasionally results are lighter than expected — rerun later
