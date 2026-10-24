# Introduction

+ urlcrazy is a typosquatting / URL mis-typing generator: it produces typo variants of a domain (omissions, swaps, fat-finger keys, etc.) and checks which are registered
+ Classic tool for spotting phishing/brand-abuse look-alike domains early
+ Prints a table with typo class, DNS-MX presence and popularity-type estimates, plain ASCII output

# Commands

1. **Generate typos of a domain and check availability:**
```bash
$ urlcrazy example.com
```

2. **CSV output for further processing:**
```bash
$ urlcrazy -f csv example.com
```
+ good for piping into sort/cut or feeding Phase/Monitoring tools

3. **Single typo "row" style / popularity check:**
```bash
$ urlcrazy -r -p example.com
```
+ `-r` gives one typo row per line, `-p` pairs it with popular/population style print

# Options

+ `-f <format>` — output format: csv, text, human
+ `-o <file>` — write results to a file
+ `-r` — "row" style, simplified one-per-line output
+ `-p` — populate/print the type-in popularity estimates

# Notes

+ Kali: `apt install urlcrazy`
+ Arch: `yay -S urlcrazy` (AUR); upstream is a plain Python script
+ Output includes whois/DNS availability flags — grep those for the cheap registered look-alikes first
+ Popularity estimates are dated heuristics; treat them as hints only
+ Combine with brand keywords in a cron job to watch for new typosquat registrations over time
