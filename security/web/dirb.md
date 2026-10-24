# Introduction
+ dirb is a classic web content scanner that brute-forces directories and files on a web server using dictionaries.
+ It inspects responses to tell real content apart from generic 404 pages, then keeps probing the paths it finds.
+ It ships with bundled wordlists, typically under `/usr/share/dirb/wordlists/`.

# Commands
1. **Scan a target with the default wordlist:**
```bash
$ dirb http://target.com
```

2. **Scan using an explicit wordlist:**
```bash
$ dirb http://target.com /usr/share/wordlists/dirb/common.txt
```

3. **Save the output with =-o= (output file):**
```bash
$ dirb http://target.com /usr/share/wordlists/dirb/common.txt -o dirb-results.txt
```

4. **Append file extensions with =-X=:**
```bash
$ dirb http://target.com /usr/share/wordlists/dirb/common.txt -X .php,.html,.bak
```

5. **Quiet output and ignore a status code:**
```bash
$ dirb http://target.com /usr/share/wordlists/dirb/common.txt -S -N 404
```

+ `-S` enables silent mode and `-N` ignores responses with that status code.

# Options
+ *-o <file>*   : save the scan output to a file.
+ *-X <exts>*   : append the comma separated extensions to every tested word.
+ *-S*          : silent mode, suppress the wizard-style progress output.
+ *-N <code>*   : ignore responses carrying this HTTP status code.
+ *-w*          : keep scanning even when warning messages appear.
+ *-a <agent>*  : send a custom User-Agent string.

## Notes
+ On Kali: `apt install dirb`.
+ On Arch: `yay -S dirb` (AUR).
+ `/usr/share/dirb/wordlists/common.txt` is the usual starting wordlist; `big.txt` trades speed for coverage.
+ Use `-X` when you already know the server's language, e.g. `-X .php` for PHP sites.
+ For a faster modern alternative see `security/web/gobuster.md` or `security/web/feroxbuster.md`.
