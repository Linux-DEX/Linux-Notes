# Introduction

+ SpiderFoot is an automated OSINT engine with 200+ data sources: DNS, WHOIS, cert transparency, breach databases, social media, paste sites, darkweb
+ The standard edition ships as a web UI plus a CLI; the web UI runs on http://127.0.0.1:5001
+ Point it at a scan target (domain, e-mail, IP, username, CIDR...) and it cross-correlates sources into a report and relationship graph
+ CLI (`spiderfoot-cli`) is a REPL wrapper around the same scan engine, handy for headless servers

# Commands

1. **Start the web UI:**
```bash
$ spiderfoot -l
```
+ Default bind is 127.0.0.1:5001, then open it locally and create a scan

2. **Start the web UI on another address/port:**
```bash
$ spiderfoot -l 0.0.0.0:7777
```

3. **Open the interactive CLI:**
```bash
$ spiderfoot-cli
```
+ Tab-completion, `help` lists every command

4. **Scan a target with all modules:**
```bash
$ spiderfoot-cli
sf> start example.com all
```

5. **Watch progress and pull results:**
```bash
sf> scans
sf> data <scanid>
```

# Options

+ `-l` — launch the web UI (optionally `address:port`)
+ `-d` — enable debug logging
+ `-m` — run only listed modules / `-M` list them

# Notes

+ Kali: `apt install spiderfoot`
+ Arch: `yay -S spiderfoot` (AUR); or clone the repo and `pip install -r requirements.txt`
+ Many integrations (Shodan, Hunter, VirusTotal...) need API keys — set them under Settings in the web UI for much better coverage
+ A full "all modules" scan against one host can take 30+ minutes and generate thousands of events; pick module sets per goal
+ Only scan assets you are authorized to assess
