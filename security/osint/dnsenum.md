# Introduction

+ dnsenum enumerates DNS info on a domain: grabs NS/MX/A records, attempts zone transfers (AXFR), performs reverse lookups on IP space and brute-forces subdomains from a wordlist
+ Perl-based, fast, and the natural successor when simple `dig` queries stop being enough
+ Also integrates Google-based subdomain lookup (only when asked) and optional whois data in the report

# Commands

1. **Basic enumeration of a domain:**
```bash
$ dnsenum example.com
```
+ prints host records and attempts an AXFR automatically

2. **Brute force with a bigger wordlist and threads:**
```bash
$ dnsenum --threads 10 -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt example.com
```

3. **Query a specific DNS server (authority, not local resolver):**
```bash
$ dnsenum --dnsserver ns1.example.com example.com
```

4. **Reverse-lookup on a specific network range discovered:**
```bash
$ dnsenum -r example-cidr? 
```
+ use reverse section of the standard run or weave manually with `--enumerate`

# Options

+ `--dnsserver` — use this DNS server instead of the system resolver
+ `--threads <n>` — parallel brute-force threads
+ `-f <file>` — wordlist file for brute-force subdomains
+ `--file <file>` — same as `-f`, alias
+ `--noreverse` — skip reverse lookups on discovered IPs (big time saver)
+ `--nocolor` — plain output for scripting

# Notes

+ Kali: `apt install dnsenum`
+ Arch: clone from GitHub and run the Perl script (needs `perl` + modules, e.g. `cpanm Net::DNS`)
+ Bigger wordlists massively change the yield; run `-f` with Linux seclists `subdomains-*.txt`
+ On large IP space, evaluate `--noreverse` first to see whether the network even answers
+ For modern style graphs, prefer amass; dnsenum is for focused, quick, single-domain runs
