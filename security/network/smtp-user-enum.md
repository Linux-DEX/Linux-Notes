# Introduction

- **smtp-user-enum** enumerates valid usernames on an SMTP server using the commands VRFY, EXPN, and RCPT TO.
- Works against most SMTP implementations unless the server disabled user-lookup commands — a classic recon step for mail-server pentest.
- The enum output gives you valid usernames; you can then password-spray (`hydra`, `medusa`) those accounts or use them as targets for phishing.

# Commands

1. **Enumerate with VRFY (classic command):**
```bash
$ smtp-user-enum -M VRFY -U users.txt -t mailserver.com
```

2. **Use EXPN (aliases expansion on sendmail-style MTAs):**
```bash
$ smtp-user-enum -M EXPN -U users.txt -t mailserver.com
```

3. **Use RCPT TO (works against most MTAs behind a proxy):**
```bash
$ smtp-user-enum -M RCPT -U users.txt -t mailserver.com -D target_domain.com
```

4. **Multi-threaded against the whole subnet:**
```bash
$ smtp-user-enum -M VRFY -U users.txt -t 192.168.1.0/24 -r 200
```

5. **Save results to file:**
```bash
$ smtp-user-enum -M VRFY -U users.txt -t mailserver.com -o users_found.txt
```

## Options

+ `-M MODE` — enumeration mode: VRFY / EXPN / RCPT.
+ `-U FILE` — list of usernames to test.
+ `-t HOST` — target host or CIDR.
+ `-d DOMAIN` — used with RCPT to add a local e-mail domain.
+ `-r N` — per-host timeout/retries (network setting).
+ `-o OUTPUT` — print results to a file.
+ `-p PORT` — SMTP port (default 25).

## Notes

- Install (Kali): `apt install smtp-user-enum` (preinstalled, per Perl module).
- Install (Arch): `yay -S smtp-user-enum` (AUR) — a Perl script; alternatively codepen from GitHub.
- Modern Exchange/O365 and hardened sendmail setups usually disable VRFY/EXPN — fall back to RCPT mode.
- Works against most real-world MTAs: postfix, zimbra, sendmail, legacy Exchange.
- Chain results into `hydra`/`medusa` for password testing — and `swaks` to manually craft SMTP exchanges.
- nmap `smtp-commands`/`smtp-vuln*` scripts and `smtp_*` are complementary alternatives.
