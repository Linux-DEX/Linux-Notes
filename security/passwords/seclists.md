# Introduction
+ SecLists is a curated collection of wordlists for security testing: usernames, passwords, URLs, fuzzing payloads, sensitive paths, and more.
+ It is not a tool - it is a large set of text files used by brute forcers, fuzzers, and scanners.
+ On Kali it lives under `/usr/share/seclists/`, sorted by category (Passwords, Discovery, Fuzzing, Usernames...).

# Commands
1. **SecLists location on Kali:**
```bash
$ ls /usr/share/seclists/
```
+ Categories include `Passwords`, `Usernames`, `Discovery`, `Fuzzing`, `Payloads`, `Web-Shells`.

2. **Use a password list with john:**
```bash
$ john --wordlist=/usr/share/seclists/Passwords/Leaked-Databases/rockyou.txt hash.txt
```

3. **Use a directory/file brute-force list with gobuster:**
```bash
$ gobuster dir -u https://example.com -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

4. **Use a fuzzing list with ffuf:**
```bash
$ ffuf -u https://example.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-small-words.txt
```

5. **Use a username list with a brute forcer such as hydra:**
```bash
$ hydra -L /usr/share/seclists/Usernames/Names/names.txt -P /usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt ssh://target
```

6. **Use a service dump list with nmap:**
```bash
$ nmap --script http-enum --script-args http-enum.fingerprintfile=/usr/share/seclists/Discovery/Web-Content/quickhits.txt target
```
+ Some scripts accept custom lists through `--script-args`.

## Options
+ *Passwords/*          : Password dictionaries (rockyou copies, top lists, leaked lists).
+ *Usernames/*          : Name and username lists for login brute force.
+ *Discovery/*          : Files for web bruteforcing, parameter fuzzing, subdomain enumeration.
+ *Fuzzing/*            : Generic payload lists for injection/fuzzing.
+ *Payloads/*           : XSS, SQLi, SSRF, command injection strings.

## Notes
+ On Kali: `apt install seclists` (installed by default in most Kali builds).
+ On Arch: `pacman -S seclists` or `yay -S seclists` (also often via BlackArch).
+ Full download from GitHub: `git clone https://github.com/danielmiessler/SecLists.git`.
+ Pick the smallest list that fits the goal - huge lists slow fuzzers massively.
+ rockyou under `/usr/share/seclists/Passwords/Leaked-Databases/` is the classic default choice.
