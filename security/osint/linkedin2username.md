# Introduction

+ linkedin2username scrapes the employee list of a company on LinkedIn and turns it into OSINT username guesslists
+ Output files contain various naming styles: `jsmith`, `jsmith1`? `j.smith`? `firstinitiallastname`, `first.last` etc., ready for password sprays or brute forcing
+ Works interactively in the terminal and requires a valid LinkedIn session (cookie) so it can page through employees

# Commands

1. **Build username lists for a company:**
```bash
$ linkedin2username -s "Company Inc"
```
+ Prompts you to paste a valid session cookie before it starts paging through employees

2. **Bias the list towards a domain and job title:**
```bash
$ linkedin2username -s "Company Inc" -d example.com -j security
```
+ `-d` produces extra variants keyed to the corporate e-mail domain, `-j` filters/joins on job titles

3. **Full-verbose output for a targeted department:**
```bash
$ linkedin2username -s "Company Inc" -f
```

# Options

+ `-s` — company name as written on LinkedIn (required)
+ `-d` — corporate domain to generate e-mail-style usernames
+ `-j` — job title keyword filter
+ `-f` — enable full/verbose name formats in the output lists

# Notes

+ Kali: `apt install linkedin2username`
+ Otherwise clone the tool from GitHub and run it with a local Python interpreter
+ Paste the `li_at` cookie from an authenticated browser session; a fresh account survives LinkedIn's automation rules better
+ It is deliberately rate-limited: a large company takes a while — let it run
+ Multiple wordlist files are produced; combine them (sort -u) with e-mail enumeration output into one spray list
