# Introduction

+ subfinder is a fast, Go-written passive subdomain discovery tool: it pulls from certificates transparency logs, public archives, Shodan/Censys-style APIs and many other open feeds
+ No packets ever hit the target domain itself — ideal for the quiet, initial phase of recon
+ Designed for pipelines: one line to stdout, small config file for extra API sources

# Commands

1. **Enumerate subdomains of a domain:**
```bash
$ subfinder -d example.com -o subs.txt
```

2. **Include every passive source (incl. noisier/rate-limited ones):**
```bash
$ subfinder -d example.com -all -o subs-full.txt
```

3. **Only show results that actively resolve to IPs:**
```bash
$ subfinder -d example.com -active -o subs-live.txt
```

4. **Pipe to resolution/HTTP probing (glass-recon pipeline):**
```bash
$ subfinder -d example.com -silent | httpx -silent -o http-200.txt
```

# Options

+ `-d` — target domain
+ `-o` — write results to a file (also `-oT` txt, `-oJ` JSON)
+ `-all` — use all passive sources, including ones needing/triggering rate limits
+ `-active` — additionally resolve candidates and print only live ones
+ `-silent` — output results only, no banners/status noise
+ `-sources crtsh,verisf`? — omit: use `-config` file to set many per-provider API keys at once
+ `-r` — custom DNS resolver list for resolution mode

# Notes

+ Kali: `apt install subfinder`
+ Arch: `yay -S subfinder` (AUR); or `go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest`
+ Setup free API keys in `~/.config/subfinder/provider-config.yaml` — coverage gets much better with even free Shodan/Censys keys
+ First run generates the config; review it before large scans
+ For thorough coverage pair it with amass (slower but deeper)
