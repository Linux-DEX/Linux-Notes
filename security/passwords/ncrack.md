# Introduction
+ ncrack is the Nmap project's network authentication cracker.
+ It supports RDP, SSH, FTP, Telnet, HTTP, POP3, SMB and more, built on Nmap-style probing technology.
+ Designed for fast, reliable network credential auditing with fine timing control.

# Commands
1. **Crack multiple services on one host:**
```bash
$ ncrack ssh://192.168.1.10 ftp://192.168.1.10 -u users.txt -p pass.txt
```
+ Plain service specifiers plus explicit username/password list files.

2. **Single target with all defaults:**
```bash
$ ncrack 192.168.1.10
```
+ Around default ports; add `-p 22,3389,21` to be total explicit.

3. **Set aggressive timing and a concurrency limit:**
```bash
$ ncrack ssh://192.168.1.10 -u users.txt -p passes.txt -T5 -g mb=100
```
+ `-T` sets overall aggressiveness (0-5); `-g mb=` sets max concurrency per service.

4. **Try credentials from a comma-separated string:**
```bash
$ ncrack ssh://192.168.1.10 --user root,admin --pass password,toor,test
```

5. **Do not encounter connection-limit issues by disconnecting on success:**
```bash
$ ncrack ssh://192.168.1.10 -u users.txt -p pass.txt -N
```
+ `-N` disables SSL/connection reuse that some services limit.

6. **Save a detailed run to a file:**
```bash
$ ncrack ssh://192.168.1.10 -u users.txt -p pass.txt -X -oN out.nmap
```

## Options
+ *--user <list>* : Comma-separated usernames or `user:file`.
+ *--pass <list>* : Comma-separated passwords or `pass:file`.
+ *-u <file>*     : Username file.
+ *-p <file>*     : Password file.
+ *-T 0-5*        : Timing aggressiveness template (paranoid to insane).
+ *-g <opts>*     : Fine-grained timing knobs like `mb=` (max brute concurrency), `cl=` (connection limit).
+ *-N*            : Disable reusing connections between attempts.
+ *-f*            : Stop on the first valid credential for a service.

## Notes
+ On Kali: `apt install ncrack`.
+ On Arch: `yay -S ncrack` (install via AUR; Nmap project software).
+ Strong goals require slow-and-steady timing or you will trigger rate limits.
+ Use `-oN`/`-oG` to write findings that are easy to parse later.
+ Explore `ncrack --help` for full module flags; some support extra per-service options.
