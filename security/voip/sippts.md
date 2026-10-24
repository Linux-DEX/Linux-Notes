# Introduction

+ SIPPTS is a multi-script suite for pentesting SIP/VoIP servers and softphones.
+ Python-based: lets you scan, enumerate, crack, sniff, and fuzz SIP endpoints from one CLI.
+ Replaces/extends the older SIPVicious-style tooling with extra scripts for media, TLS, and pivoting.
+ Each capability runs as a subcommand of `sippts`.

# Commands

1. **Discover SIP servers on a target or subnet:**
```bash
$ sippts svscan -i 192.168.1.0/24
```

2. **Enumerate extensions / users:**
```bash
$ sippts svenum -i 192.168.1.10 -e 100-999
```

3. **Crack a SIP password:**
```bash
$ sippts svcrack -i 192.168.1.10 -u 100 -w pass.txt
```

4. **SIP proxy / server analyse:**
```bash
$ sippts svserver -i 192.168.1.10
```

5. **SIP credentials leak scan (timing/error oracle):**
```bash
$ sippts svleak -i 192.168.1.10
```

6. **SIP TLS / SIPS endpoints scan:**
```bash
$ sippts svscan -i 192.168.1.10 -p 5061 --tls
```

## Options

+ `-i` — target IP/subnet.
+ `-e` — extension range to enumerate.
+ `-w` — password wordlist.
+ `-p` — SIP port.
+ `--tls` — force SIP over TLS.

## Notes

+ Run from a directory with `chmod +x` on all scripts, or invoke the `sippts` wrapper.
+ Check the project GitHub for the exact subcommand set — it evolves between releases.
+ On Kali: `apt install sippts`.
+ On Arch: `yay -S sippts-git` (AUR).
+ Requires Python 3 and common libs (netifaces, paramiko, etc. — see `pip install -r requirements.txt`).
+ Use responsibly — enumeration and cracking against live PBXes trigger alarms.
