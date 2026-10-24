# Introduction
+ eapmd5pass extracts EAP-MD5 challenge/response pairs from packet captures and performs a dictionary attack against them.
+ EAP-MD5 is a legacy inner method used in 802.1X networks (often with Cisco LEAP-like setups) that stores no strong secrets — each mschap/challenge pair is crackable offline.
+ Works on tcpdump/pcap files so you can grab traffic passively and crack it later.

# Commands
1. **Run the dictionary attack against a capture:**
```bash
$ eapmd5pass -r capture.pcap -w /usr/share/wordlists/rockyou.txt
```
+ The first `-w` (wordlist) plus `-r` (capture) is all you need; repeat `-w` for extra wordlists.

2. **Point at a specific interface for live cracking:**
```bash
$ sudo eapmd5pass -i eth0 -w wordlist.txt
```
+ Captures EAP traffic directly off the wire.

## Options
+ *-r*   : pcap capture file to read challenges from
+ *-w*   : wordlist file; repeatable for multiple lists
+ *-i*   : live capture on this interface instead of reading a file
+ *-v*   : verbose progress output

# Notes
+ On Kali: `apt install eapmd5pass`.
+ On Arch: install via AUR (no official repo package).
+ EAP-MD5 only proves identity, it never encrypts — networks using it should be migrated to PEAP/TTLS with MS-CHAPv2 or EAP-TLS.
+ Combine with tcpdump/airodump-ng filtering on EAP frames to grab the challenge cleanly first.
+ For LEAP (Cisco's 802.1X variant) use the related `asleap` tool instead.
