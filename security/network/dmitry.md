# Introduction

- **dmitry** (Deepmagic Information Gathering Tool) is a simple command-line passive recon tool bundled with Kali.
- It collects whois records, hostnames, DNS data, possible subdomains and email addresses for a target domain.
- It can also perform a basic TCP port scan against the host with the `-p` flag.
- Best used early in recon to gather OSINT before active scanning.

# Commands

1. **Gather everything about a domain and save output:**
```bash
$ dmitry -winsepo out.txt target.com
```
+ `-w` whois, `-i` info, `-n` netrange/hosts, `-s` subdomains, `-e` emails, `-o` output file.

2. **Only whois lookup:**
```bash
$ dmitry -w target.com
```

3. **Harvest email addresses only:**
```bash
$ dmitry -e target.com
```

4. **Basic TCP port scan of the target:**
```bash
$ dmitry -p target.com
```
+ Add `-f` to also do an FTP banner grab on any open port 21.

## Options

+ `-w` — perform a whois lookup on the domain.
+ `-n` — retrieve netrange and hostnames from whois data.
+ `-s` — search for possible subdomains via search engines.
+ `-e` — extract email addresses from search results.
+ `-p` — TCP port scan; `-fb` grabs banners from open ports.
+ `-o file` — write all results to a file.

## Notes

- Install (Kali): `apt install dmitry` (usually preinstalled).
- Install (Arch): `pacman -S dmitry` or from AUR: `yay -S dmitry`.
- Subdomain/email discovery uses search engines, so results depend on Google/Bing rate limits.
- Passive by default except `-p`; safe if you want to stay quiet.
- Combine with `whois` and `dnsrecon` for deeper domain intelligence.
