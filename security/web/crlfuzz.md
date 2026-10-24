# Introduction
+ CRLFuzz is a Go based scanner that checks web servers for CRLF (HTTP response) injection vulnerabilities.
+ CRLF injection lets an attacker split the response and control headers or body — leading to XSS, cache poisoning and log issues.
+ It takes URLs from flags or stdin, so it chains cleanly with subdomain/crawler pipelines.

# Commands
1. **Scan a single URL:**
```bash
$ crlfuzz -u http://target.com
```

2. **Scan many URLs from a file with =-w= (wordlist, accepts a URL list):**
```bash
$ crlfuzz -w urls.txt
```

3. **Route traffic through a proxy with =-x=:**
```bash
$ crlfuzz -u http://target.com -x http://127.0.0.1:8080
```

4. **Save the vulnerable targets with =-o=:**
```bash
$ crlfuzz -w urls.txt -o vulnerable.txt
```

5. **Pipe URLs from another tool:**
```bash
$ subfinder -d target.com | httpx | crlfuzz -s
```

+ `-s` reads the URL list from stdin instead of a file.

# Options
+ *-u <url>*    : scan a single target URL.
+ *-w <file>*   : file with one URL per line to scan.
+ *-x <url>*    : HTTP/SOCKS proxy to route the requests through.
+ *-o <file>*   : write vulnerable URLs to a file.
+ *-c <n>*      : number of concurrent threads.
+ *-s*          : read URL list from stdin.

## Notes
+ On Kali: `apt install crlfuzz` (or `go install github.com/dwisiswant0/crlfuzz/cmd/crlfuzz@latest`).
+ On Arch: `yay -S crlfuzz` (AUR) or `go install github.com/dwisiswant0/crlfuzz/cmd/crlfuzz@latest`.
+ Confirm findings in a proxy (`security/web/zaproxy.md` or Burp) — the classic way is sending two headers and looking for the reflected marker.
+ CRLFuzz looks only for response splitting; for cache variants see `security/web/web-cache-vulnerability-scanner.md`.
+ Feeding it output from `httpx` (live hosts) keeps the scan fast and focused.
