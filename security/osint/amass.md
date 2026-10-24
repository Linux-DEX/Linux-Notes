# Introduction

+ amass is the heavyweight of the OWASP Amass project: deep subdomain enumeration plus network mapping using collected data from dozens of APIs, certificate logs, archives and malware feeds
+ Beyond one-shot enumeration it builds an intel graph/database over scans, allowing difference tracking ("what is new since last month") and rich visualization
+ Subcommands: `intel`, `enum`, `viz`, `track`, `db`; `enum` is the one most used for plain subdomain hunting

# Commands

1. **Simple enumeration of subdomains:**
```bash
$ amass enum -d example.com -o out.txt
```

2. **Map an organization's assets (no domain needed):**
```bash
$ amass intel -org "Target Company Inc"
```
+ pulls domains associated with the org from cert logs and other sources

3. **Deep/loud mode with wordlist brute forcing and IP resolution:**
```bash
$ amass enum -active -brute -w /usr/share/wordlists/dnsmap.txt -ip -d example.com
```

4. **Visualize the assembled graph in a browser?  — local d3 output:**
```bash
$ amass viz -d3 -d example.com -dir ~/.local/share/amass
```
+ writes a D3 web visualization of the collected network map

5. **Track changes between runs (difference reporting):**
```bash
$ amass track -d example.com -last 2 -dir ~/.local/share/amass
```

# Options

+ `enum` main flags: `-d` domain, `-o` text output, `-ip` resolve IPs, `-json`/`-o` file types
+ `enum -passive` — never touch the target, only open sources
+ `enum -active` — actively verify each find (DNS probing and more)
+ `enum -brute -w` — brute-force mode with a wordlist
+ `intel -org` / `intel -whois -d` — entity/organization/cert-based discovery
+ `viz -d3` — network graph visualization output
+ `-dir` — where the built-in storage/graph database lives

# Notes

+ Kali: `apt install amass`
+ Arch: `yay -S amass` (AUR); or `go install github.com/owasp-amass/amass/v4/...@latest`
+ Deep scans (esp. `-active -brute`) grab data from many APIs and are slow — run them unresticted in the background, hours are normal
+ Free-tier API keys (Shodan, Censys, etc.) massively deepen enum coverage; set them in the config file
+ Use `-passive` when silence matters; that mode never sends a packet to the target
+ Its database makes amass best used across engagements: run it repeatedly, `track` the new findings
