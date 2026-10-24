# Introduction

+ SIP Army Knife is a small Pentester-oriented script for basic SIP testing and brute-force work.
+ Mostly Python: probes user agents, brute-forces REGISTER credentials, and does simple EDA (error-driven analysis) probing.
+ Older and lighter than SIPVicious / SIPPTS — good as a one-liner check, short note tool.
+ Interacts with the Asterisk/FreePBX-style AMI and manager interfaces too.

# Commands

1. **Launch the interactive menu:**
```bash
$ siparmyknife
```
+ Presents a numbered menu to pick scanning, brute force, or info gathering actions.

2. **Run a specific action directly:**
```bash
$ siparmyknife --help
```
+ Displays the available modes and flags — the tool has evolved, check what your build exposes.

3. **Typical brute force attempt against a host:**
```bash
$ siparmyknife -t 192.168.1.10 -u 100 -w pass.txt
```

## Options

+ `-t` — target host/IP.
+ `-u` — username/extension.
+ `-w` — password wordlist.
+ `-p` — SIP port.
+ `--help` — list available modes.

## Notes

+ The project is somewhat dormant; prefer SIPVicious or SIPPTS for serious SIP auditing.
+ Useful as a quick check on Asterisk Manager (AMI) credentials.
+ On Kali: `apt install siparmyknife`.
+ On Arch: `yay -S siparmyknife` (AUR).
+ Read the source before trusting cracked creds — some modes are proof-of-concept quality.
