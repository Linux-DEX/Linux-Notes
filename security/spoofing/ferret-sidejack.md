# Introduction
+ ferret is a Windows packet sniffer that reconstructs web sessions from live traffic for sidejacking.
+ Part of the classic Ferret/Hamster pair (from Robert Graham of Hacker Eye) for HTTP cookie theft demos.
+ Extracts cookies and session tokens (and basic-auth credentials) from any unencrypted traffic it sees.
+ Runs on Windows with .NET originally; the concept lives on in modern tools like wikr and bettercap modules.

# Commands
1. **Basic live sniffing and session reconstruction (Windows / .NET environment):**
```bash
$ ferret -i 0
```
+ On Windows, `-i 0` selects the first interface by index (WinPcap numbering).

2. **Sweep up cookies for hamster to replay off a saved capture:**
```bash
$ ferret -r victim_traffic.pcap
```
+ Processes a pcap and emits the same feed data Hamster expects.

3. **Filter to wireless interface with a specific name:**
```bash
$ ferret -i 2
```
+ Use `netsh interface show interface` or ferret's `-i` enumeration to find index numbers.

4. **Write a batch feed of captured cookies to an output file:**
```bash
$ ferret -r capture.pcap > feed.txt
```
+ The feed file gets consumed by hamster when sidejacking from saved captures.

## Options
+ `-i N` — live capture on interface index N (WinPcap).
+ `-r FILE` — read a saved pcap capture and process it in offline mode.

## Notes
+ Note: this is a Windows/.NET legacy tool — on Kali it may not be packaged at all; check `apt search ferret-sidejack`.
+ In Kali the related tools (`hamster-sidejack`, `ferret-sidejack` metapackages) were removed over time; modern equivalents are `bettercap` or Wikr/`wifipumpkin3` plugins.
+ Only unencrypted HTTP traffic yields cookies — HTTPS sessions are invisible to ferret.
+ Historically pre-2009: expected to work with the plain HTTP sites of that era.
+ Try `hamster-sidejack` alongside it in a lab PC to replay ferret's captured cookies.
