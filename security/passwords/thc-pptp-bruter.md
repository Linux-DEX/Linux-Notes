# Introduction
+ thc-pptp-bruter brute-forces the MS-CHAPv2 authentication used by PPTP VPN endpoints.
+ Part of the THC (The Hacker's Choice) tool collection.
+ Nearly obsolete today - PPTP itself is deprecated in favour of IPsec and WireGuard.

# Commands
1. **Brute force a PPTP VPN endpoint with a wordlist:**
```bash
$ thc-pptp-bruter -w host -p list.txt
```
+ `-w` is the host, `-p` the password file.

2. **Target a specific port:**
```bash
$ thc-pptp-bruter -w host:1723 -p list.txt
```

3. **Use a user/password combination file:**
```bash
$ thc-pptp-bruter -w host -p list.txt -u userlist.txt
```

4. **Adjust the parallel attempts:**
```bash
$ thc-pptp-bruter -w host -p list.txt -l 4
```

5. **Full options summary:**
```bash
$ thc-pptp-bruter --help
```

## Options
+ *-w <host>*   : Target host.
+ *-p <file>*   : Password file.
+ *-u <file>*   : Username file.
+ *-l <n>*      : Number of parallel connection attempts.
+ *-v*          : Verbose output.
+ *--help*      : Full usage.

## Notes
+ On Kali: `apt install thc-pptp-bruter` (Kali repo, part of thc-ipv4 or standalone tools).
+ On Arch: `yay -S thc-pptp-bruter` (install via AUR).
+ PPTP is broken by design (MS-CHAPv2 is crackable); recommend moving to IPsec/WireGuard.
+ Mostly historical/benchmark value today; few real-world PPTP endpoints remain.
+ Only use against systems you own or have explicit permission to test.
