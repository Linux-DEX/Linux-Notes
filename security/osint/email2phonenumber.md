# Introduction

+ email2phonenumber is an OSINT script that maps an e-mail address to the register's mobile phone number without exploits
+ It abuses public password-reset / account-recovery flows: some sites display a masked phone number (`••••• ••12`), which the script uses to confirm ownership of the e-mail
+ Its brute-force module then recovers the remaining digits and prints the full number candidates

# Commands

1. **Show usage:**
```bash
$ email2phonenumber -h
```

2. **Run the mumberbrute module against a target e-mail:**
```bash
$ email2phonenumber -e victim@email.com -m mumberbrute
```
+ `-e` target e-mail, `-m` module name (mumberbrute is the main one)

# Notes

+ Kali: `apt install email2phonenumber`
+ Elsewhere: clone `martinvigo/email2phonenumber` and `pip install -r requirements.txt` from the repo
+ It drives real browser sessions through reset pages, so an up-to-date Selenium/Chrome setup is required
+ Short by design: one e-mail in, phone digits out; run inside a proxy/VPN because reset pages rate-limit and log attempts
+ Success depends on the script's site patterns staying current — update from upstream before use
+ Only use against accounts/numbers you are legally authorized to investigate
