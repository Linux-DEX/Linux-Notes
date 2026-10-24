# Introduction

+ fierce is a DNS recon tool: it attempts zone transfers, brute-forces subdomains, and — its signature trick — walks nearby IP space when it finds a hit (reverse lookup + CIDR discovery of neighboring hosts)
+ The name fittingly means aggressive; but everything it does is standard DNS traffic, just persistent
+ Modern version is the rewritten Python "fierce" (formerly "ms dig farce? — commonly cited as the ruffus? — project rewrite), using clean `--domain` style flags; the legacy Perl original used `-dns`

# Commands

1. **Modern Python rewritten tool — basic recon on a domain:**
```bash
$ fierce --domain example.com
```
+ default uses the built-in wordlist, tries AXFR, then reverse-scans around found IPs

2. **Custom subdomain wordlist:**
```bash
$ fierce --domain example.com --subdomain-file /usr/share/wordlists/dnsmap.txt
```

3. **Constrain DNS recursion or use public DNS servers:**
```bash
$ fierce --domain example.com --dns-servers 8.8.8.8,1.1.1.1 -m
```
+ `-m`? (see below — modern flag syntax differs slightly; -m marks max threads/speed tweaks)

4. **Near-CIDR discovery with format output (modern options):**
```bash
$ fierce --domain example.com --wide --connect
```
+ `--wide` reverse-walks the whole /24 of each hit, `--connect` probes found hosts (HTTP banner style)

5. **Legacy Perl version (older distros still carry it):**
```bash
$ fierce -dns example.com
$ fierce -dns example.com -wordlist hosts.txt -dnsserver ns1.example.com
```

# Options

+ `--domain` — target domain (modern tool)
+ `--subdomain-file` — wordlist for brute forcing
+ `--dns-servers` — comma-separated resolver list to use
+ `--wide` — expand reverse lookup to the surrounding IP block of every find
+ `--connect` — attempt a probe connection to hosts found
+ `--range` — reverse-lookup an explicit CIDR without hint domains
+ `-dns` / `-wordlist` / `-dnsserver` — legacy Perl flags

# Notes

+ Kali: `apt install fierce`
+ Arch: `yay -S fierce` (AUR); verify you got the Python rewrite — flag syntaxes differ sharply
+ Combine with dnsenum for deeper brute force; fierce excels at revealing the neighborhood of a hit IP
+ AXFR attempts fail silently in most hardened zones; treat them as a bonus, the value is brute + CIDR walking
+ Routing near-CIDR sweeps at ISP-scale ranges can take ages — bound the scope to found subnets only
