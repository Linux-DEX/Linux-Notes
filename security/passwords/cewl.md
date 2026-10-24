# Introduction
+ CeWL is a custom wordlist generator that spiders a website to a given depth and returns a list of unique words.
+ It can also build a list of email addresses and usernames found on the site.
+ Useful for creating targeted wordlists for password attacks against an organisation.

# Commands
1. **Spider a site and print the wordlist:**
```bash
$ cewl -d 2 -m 5 https://example.com
```
+ `-d` sets spider depth, `-m` sets the minimum word length.

2. **Write the output to a file:**
```bash
$ cewl -d 2 -m 5 -w out.txt https://example.com
```

3. **Include numbers in the wordlist:**
```bash
$ cewl -d 2 -m 5 --with-numbers -w out.txt https://example.com
```

4. **Extract email addresses from the site:**
```bash
$ cewl -d 2 -e -m 5 https://example.com
```

5. **Authenticate to a protected site:**
```bash
$ cewl -d 2 -a -u user:pass https://example.com
```
+ `-a` enables authentication, `-u` takes `user:password`.

6. **Login page keyword harvesting:**
```bash
$ cewl -m 3 -d 0 -w login-words.txt https://example.com/login
```
+ Depth 0 stays on one page, ideal for grabbing hints and placeholders.

## Options
+ *-d <n>*          : Spider depth (default 2).
+ *-m <n>*          : Minimum word length.
+ *-w <file>*       : Write output to a file.
+ *-e*              : Include email addresses in the output.
+ *--with-numbers*  : Accept words containing numbers.
+ *-a*              : Use HTTP authentication.
+ *-u <user:pass>*  : Credentials for authenticated spidering.
+ *--placeholder*   : Replace matched terms with a placeholder string.

## Notes
+ On Kali: `apt install cewl` (bundled with Kali by default).
+ On Arch: `yay -S cewl` (install via AUR).
+ Feed the output into john/jtr or hashcat rule sets for better hit rates.
+ Always spider your own site or one you have permission to test.
+ Combine with `rsmangler` or `pack` to further mutate the generated words.
