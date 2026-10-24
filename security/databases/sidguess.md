# Introduction
+ sidguess brute-forces the Oracle System ID (SID) — the required first key for talking to an Oracle instance.
+ Given an IP address with a running TNS listener, it hammers connection attempts with candidate SIDs until one answers.
+ SIDs gate everything: once you have a valid SID you can enumerate further (oscanner, tnscmd10g) or try logins (odat, sqlplus).
+ Pre-recon with a port scan: SID guessing is pointless unless 1521 (or another listener port) is confirmed open.

# Commands
1. **Basic SID brute force against a listener host:**
```bash
$ sidguess -r 192.168.10.20 -d wordlist.txt
```
+ `-r` is the target host, `-d` the dictionary of candidate SIDs.

2. **Guess against a non-default listener port:**
```bash
$ sidguess -r 192.168.10.20 -p 1525 -d /usr/share/sidguess/sids.txt
```

3. **Seed with the common installed-by-default SIDs:**
```bash
$ grep -iE "^(orcl|xe|XEXDB|prod|test|orcl1|clpdb|xe2)" sids.txt > common.txt
$ sidguess -r 192.168.10.20 -d common.txt
```
+ Most real instances still run one of a handful of stock SIDs.

4. **Generate a wordlist from the company name first:**
```bash
$ cewl https://target.local | sort -u > company.txt
$ sidguess -r 192.168.10.20 -d company.txt
```
+ Oracle SIDs frequently match the project/company name — a targeted list beats a big one.

5. **Verify a hit before moving on:**
```bash
$ tnscmd10g ping -p 1521 -h 192.168.10.20
```
+ Confirms the listener is the one you just validated a SID against.

## Options
+ `-r HOST` — target host running the listener (required).
+ `-p PORT` — listener port, default 1521.
+ `-d FILE` — dictionary file containing one SID per line.
+ No thread options: it is a slow, sequential tool — trim wordlists before use.

## Notes
+ Install on Kali: historically `apt install sidguess` (kali-tools-database metapackage pulls it); if absent, fetch from the tool author's old site/Kali tools git.
+ Arch: no package — script the same idea with `odat sidguesser` (`yay -S odat`) or `nmap --script oracle-sid-brute target`.
+ Listening on a fast link, ~200-400 guesses/min is normal; schedule it, don't babysit it.
+ Combined flow: `nmap -p1521` → `sidguess` → `oscanner -v` → `odat passwordguesser`.
+ Use a responsible rate or the listener's connection limit can DoS it — always flag this in student labs.
