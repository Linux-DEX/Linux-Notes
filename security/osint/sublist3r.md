# Introduction

+ sublist3r enumerates subdomains by scraping search engines (Google, Yahoo, Bing, Baidu, Ask) plus passive sources like Netcraft, VirusTotal, crtsh and DNSdumpster
+ Python, classic Kali tool, no API keys required for the base flow
+ Includes an optional brute-force mode using a wordlist and a port-scan flag for discovered hosts

# Commands

1. **Enumerate subdomains of a domain:**
```bash
$ sublist3r -d example.com -o out.txt
```

2. **Verbose run so you can see which engine is being scraped:**
```bash
$ sublist3r -d example.com -v
```

3. **Brute-force subdomains with a wordlist (active queries):**
```bash
$ sublist3r -d example.com -b -f /usr/share/wordlists/SecLists/Discovery/DNS/deep-scan-domain.txt
```

4. **Only show subdomains with open HTTP ports (service scan):**
```bash
$ sublist3r -d example.com -p 80,443
```

5. **Limit engines to avoid CAPTCHA walls:**
```bash
$ sublist3r -d example.com -e google,netcraft,crtsh
```

# Options

+ `-d` — target domain
+ `-o` — output file (one subdomain per line)
+ `-v` — verbose mode
+ `-b` — enable brute force with the `-f` wordlist
+ `-f` — wordlist file for brute forcing
+ `-p` — check TCP ports on found subdomains
+ `-t` — number of threads
+ `-e` — comma-separated engine list

# Notes

+ Kali: `apt install sublist3r`
+ Arch: `yay -S sublist3r` (AUR); or clone the repo and `pip install -r requirements.txt`
+ Written originally for Python 2, keep the maintained fork or Kali's patched package when running on modern systems
+ Search-engine scraping gets CAPTCHA-blocked fast — moderate threads and pause between runs
+ Legacy but still handy; for heavy sweeps prefer amass + subfinder and keep sublist3r for search-engine-only insight
