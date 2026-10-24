# Introduction
+ WFuzz is a web fuzzer that substitutes the `FUZZ` keyword in a request with values from a wordlist.
+ It can fuzz file and directory names, parameters, headers, cookies, methods and bodies.
+ Flexible filtering (`--hc`, `--hl`, `--hw`) hides responses you don't care about.

# Commands
1. **Fuzz directories and files with =-w= (wordlist) and =-u= (url):**
```bash
$ wfuzz -c -w /usr/share/wordlists/dirb/common.txt -u http://target.com/FUZZ
```

+ `-c` adds colored output for easier reading.

2. **Hide noise with =--hc= / =--hl= / =--hw= (hide code / lines / words):**
```bash
$ wfuzz -c -w common.txt -u http://target.com/FUZZ --hc 404
$ wfuzz -c -w common.txt -u http://target.com/FUZZ --hl 0 --hw 12
```

3. **Switch method with =-X= and send a body with =-d=:**
```bash
$ wfuzz -c -X POST -d "user=FUZZ" -w users.txt -u http://target.com/login
```

4. **Fuzz cookies with =-b=:**
```bash
$ wfuzz -w payload.txt -b "session=FUZZ" -u http://target.com/admin.php
```

5. **Fuzz two positions at once:**
```bash
$ wfuzz -w users.txt -w passes.txt -d "u=FUZZ&p=FUZ2Z" -u http://target.com/login
```

# Options
+ *-c*          : colorize output.
+ *-w <file>*   : wordlist that replaces the `FUZZ` keyword.
+ *-u <url>*    : target URL containing `FUZZ` (and `FUZ2Z` etc. for more lists).
+ *--hc <n>*    : hide responses with this HTTP status code.
+ *--hl <n>*    : hide responses with this many lines.
+ *--hw <n>*    : hide responses with this many words.
+ *-X <method>* : HTTP method to use (GET default).
+ *-d <data>*   : request body for POST/PUT requests.
+ *-b <cookie>* : send a cookie.

## Notes
+ On Kali: `apt install wfuzz`.
+ On Arch: `yay -S wfuzz` (AUR) or `pipx install wfuzz`.
+ First run a baseline request (`rc`, `rl`, `rw` shown in the banner) then hide those counts.
+ Multiple wordlists use `FUZ2Z`, `FUZ3Z` naming per position.
+ For pure content discovery see `security/web/gobuster.md`; for parameter injection see `security/web/sqlmap.md`.
