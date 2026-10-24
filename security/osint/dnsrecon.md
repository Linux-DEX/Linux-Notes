# Introduction

+ dnsrecon is a Python enumeration tool covering most DNS recon needs: standard enumerations, zone transfers, brute force, reverse lookups, TLD expansions, SRV discovery, cache snooping and more
+ Works in both quiet (against a single NS) and bulk (tld / google dorking) modes with one consistent CLI
+ A staple on Kali for pentest DNS footprints

# Commands

1. **Standard enumeration against a domain:**
```bash
$ dnsrecon -d example.com -t std
```
+ grabs NS/MX/SOA/A/AAAA/etc. and attempts a zone transfer

2. **Brute-force subdomains with a wordlist:**
```bash
$ dnsrecon -d example.com -t brute -D /usr/share/wordlists/dns-wordlist.txt
```

3. **Force it against a specific (authoritative) NS server:**
```bash
$ dnsrecon -d example.com -t std -n ns1.example.com
```

4. **Zone-transfer walk (AXFR) directed attempt:**
```bash
$ dnsrecon -d example.com -t zonewalk -c /tmp/axfr.txt 2>/dev/null
```
+ check the output CSV/txt for dumped records if the server misconfigures AXFR

5. **Scan SRV records to find services (SIP, LDAP...):**
```bash
$ dnsrecon -d example.com -t srv
```
+ invaluable on AD environments, services spill hostnames

# Options

+ `-d` — target domain
+ `-t` — scan type: std, brute, zonewalk, srv, snoop, tld, range, google
+ `-n` — name server to query against (default is system resolvers)
+ `-D` — brute-force wordlist file (used with `-t brute`)
+ `-c` — write output to CSV/axfr file
+ `-o` — save results file (xml, json output styles)
+ `--range` — reverse DNS scan of a network range (with `-t range`)

# Notes

+ Kali: `apt install dnsrecon`
+ Arch: `pip install dnsrecon` or clone from GitHub and `pip install -r requirements.txt`
+ `-t snoop` (cache snooping) is rarely useful but unique — worth knowing it exists
+ Use `-n` with the authoritative server for delineate false negatives caused by local resolvers
+ Pairs well with (later) amass for long-running, graphed enumeration
