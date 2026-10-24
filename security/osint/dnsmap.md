# Introduction

+ dnsmap is an old-school but effective tool that brute-forces subdomains and internal hostnames from a wordlist via active DNS queries
+ Also detects local/any "wildcard" trickiness? Not really — but it reports stale/“interesting” IPs including private/loopback answers you can triage quickly
+ Small, dependency-light, still in Kali repos; fine for quick checks when big frameworks (amass) are overkill

# Commands

1. **Brute-force a domain with the built-in list:**
```bash
$ dnsmap example.com
```

2. **Use a custom wordlist:**
```bash
$ dnsmap example.com -w /usr/share/wordlists/leaked-hosts.txt
```

3. **Save results as plain text and CSV:**
```bash
$ dnsmap example.com -w subdomains.txt -r /tmp/dnsmap-results -c /tmp/dnsmap.csv
```

4. **Slow down to be polite (ms delay between queries):**
```bash
$ dnsmap example.com -w subs.txt -d 3000
```

# Options

+ `-w` — custom wordlist file
+ `-r` — save results to a regular file
+ `-c` — save results as CSV
+ `-d` — delay in ms between queries
+ `-i` — ignore an IP in results (e.g. a wildcard sinkhole)

# Notes

+ Kali: `apt install dnsmap`
+ Arch: `yay -S dnsmap` (AUR)
+ Active brute force means noisy DNS traffic — filter results by ignoring the wildcard IP
+ For modern/edge workflows prefer subfinder/amass; dnsmap is mostly legacy/fast triage
+ Bundle with `/usr/share/seclists/Discovery/DNS/` wordlists for much higher hit rates
