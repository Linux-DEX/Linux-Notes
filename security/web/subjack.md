# Introduction
+ Subjack is a Go tool that detects vulnerable subdomains ready for subdomain takeover.
+ It fingerprints DNS CNAME/alias records against a list of services (Heroku, GitHub Pages, S3, etc.) that can be claimed.
+ Input is simply a text file of subdomains, so it chains well with subfinder/httpx/recon-ng output.

# Commands
1. **Check a list of subdomains:**
```bash
$ subjack -w subs.txt -t 10 -ssl -v
```

2. **Many of the settings are just reasonable defaults; a quieter run:**
```bash
$ subjack -w subs.txt
```

3. **Use a custom fingerprint file with =-c=:**
```bash
$ subjack -w subs.txt -c custom-fingerprints.json
```

+ `-c` points at subjack's own JSON fingerprint format when you audit a private service.

4. **Save the results:**
```bash
$ subjack -w subs.txt -o takeover.txt
```

5. **Scan a single domain directly:**
```bash
$ subjack -u target.com
```

# Options
+ *-w <file>*  : wordlist of subdomains to check.
+ *-t <n>*     : number of concurrent threads.
+ *-ssl*       : verify the fingerprints over HTTPS responses.
+ *-v*         : verbose output (shows attempted/probed subdomains).
+ *-c <file>*  : path to a custom fingerprint configuration file.
+ *-o <file>*  : write the takeover findings to a file.
+ *-u <host>*  : check a single hostname instead of a list file.

## Notes
+ On Kali: `apt install subjack` (or `go install github.com/haccer/subjack@latest`).
+ On Arch: `yay -S subjack` (AUR) or the go install line above.
+ Feed it `-w` output from a recon pass; `subfinder` plus `httpx` live-host filtering keeps it fast.
+ A fingerprint hit is not proof of takeover — register the service, host a marker file, and verify the claim manually.
+ For a second opinion on CNAMEs, check them directly with `dig <sub> CNAME`.
