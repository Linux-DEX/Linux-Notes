# Introduction

+ massdns is a high-performance, concurrent DNS resolver script written in C: it fires massive amounts of asynchronous DNS queries out of a text list of domains and a list of resolvers
+ The workhorse behind subdomain brute force & validation: you generate the candidate list, massdns resolves it fast
+ Ships also with helper scripts (subbrute integration) and multiple output formats

# Commands

1. **Basic sweep of a domain list using A queries:**
```bash
$ massdns -s 1000 -t A -o S -r resolvers.txt domains.txt
```
+ `-s` queries per second? (concurrency), `-t A` record type, `-o S` output style, `-r` resolver list

2. **Save full results to a file:**
```bash
$ massdns -s 500 -t A -o S -r resolvers.txt domains.txt -w results.txt
```

3. **Chained with subbrute to discover subdomains:**
```bash
$ ./scripts/subbrute.py example.com names.txt | massdns -r resolvers.txt -t A -o S -w found.txt
```

# Options

+ `-r <file>` — resolver list (one IP per line; keep it fresh or everything fails)
+ `-s <n>` — number of concurrent connections or QPS depending on mode
+ `-t <type>` — DNS query record type (A, AAAA, MX, TXT, ANY...)
+ `-o S | L | n` — output style: `S` summary, `L` ndjson, `n` native DNS packet
+ `-w <file>` — write full output to file
+ `-i <sec>` — interval for re-resolution loops

# Notes

+ Kali: `apt install massdns`
+ Arch: `yay -S massdns` (AUR); or clone and `make install`
+ Public resolver lists age horribly — check `resolvers.txt` from GitHub lists (e.g. tru7/n0kovo) or your own scan first
+ Set `-s` carefully; too fast hammering your upstream DNS/network generates complaints
+ Great when paired: `subfinder`/`amass` output file → massdns to verify which resolve
