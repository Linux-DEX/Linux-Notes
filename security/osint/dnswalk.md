# Introduction

+ dnswalk is a Perl script that queries a zone's AXFR and checks the returned records for consistency and common errors
+ Finds misconfigurations admins miss: CNAMEs pointing to other CNAMEs, missing glue, illegal characters, dangling records
+ Attacker use: an old, sloppily maintained zone still permitting transfers dumps its entire inventory of hosts at once

# Commands

1. **Check a zone — note the mandatory trailing dot:**
```bash
$ dnswalk example.com.
```

2. **Recursive check of every zone it finds:**
```bash
$ dnswalk -r example.com.
```

3. **Point the zone file check at a specific server (e.g. a name server flagged in the parent zone):**
```bash
$ dig NS example.com. +short
$ dnswalk -r -i example.com.
```

# Options

+ `-r` — recurse into child zones it can also AXFR
+ `-i` — check for illegal characters in hostnames
+ `-l` — check for lame delegations
+ `-a` — report duplicates? (use monit style simple grep)
+ `-d` — dump the received zone data to stdout for inspection
+ `-F` — fully qualified check? — keep the common three (-r, -i, -l) in mind

# Notes

+ Kali: `apt install dnswalk`
+ Arch: `yay -S dnswalk` (AUR); needs `perl` with DNS modules (`cpanm Net::DNS`)
+ The trailing dot on the domain argument is mandatory — without it, zone lookups fail
+ Most hardened zones refuse AXFR; dnswalk mirrors this failure, so it doubles as a quick AXFR health test
+ Pair with dnsrecon `-t zonewalk` for a friendlier/CLI-colored dump
