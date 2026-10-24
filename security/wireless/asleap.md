# Introduction
+ asleap recovers Cisco LEAP (Lightweight Extensible Authentication Protocol) passwords from captures of the LEAP challenge/response.
+ Uses the fact that LEAP's MsCHAPv2 challenge-response scheme is weak and susceptible to offline dictionary attacks.
+ Can read pcap captures or sniff live, and works against Cisco LEAP-based 802.1X deployments.

# Commands
1. **Crack LEAP passwords from a capture file:**
```bash
$ asleap -r capture.pcap -w /usr/share/wordlists/rockyou.txt
```
+ `-r` is the pcap containing the challenge/response frames, `-w` the wordlist.

2. **Capture live from an interface:**
```bash
$ sudo asleap -i eth0 -w wordlist.txt
```
+ Sniffs the network and shows found LEAP users plus attempted hashes for cracking.

3. **Use a pre-generated hash database (genkeys shares this workflow):**
```bash
$ genkeys -r wordlist.txt -f output.idx
$ asleap -r capture.pcap -W output.idx
```
+ genkeys builds an NT-hash index; asleap's `-W` reads that index for much faster lookups.

## Options
+ *-r*   : pcap capture file with LEAP authentication frames
+ *-w*   : wordlist file to dictionary-attack
+ *-i*   : interface to do a live packet capture
+ *-W*   : hash index file built by genkeys for fast lookup
+ *-v*   : verbose output

# Notes
+ On Kali: `apt install asleap`.
+ On Arch: install via AUR (unmaintained upstream; build from source if the AUR package is stale).
+ LEAP is deprecated — modern Cisco deployments use PEAP/MS-CHAPv2 or EAP-TLS; test for LEAP with `airodump-ng` seeing 802.1X frames.
+ Only the challenge and response go over the wire, so any attacker on the lancopy can crack it offline later.
+ For MS-CHAPv2 (PEAP) cracking use `asleap`'s sibling `eapmd5pass` or `chapcrack`/hashcat MPPE modes.
