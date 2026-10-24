# Introduction
+ FFuf (Part and Par Forms Fast Web Fuzzer) is a fast web fuzzer (directory busting + parameter fuzzing) written in Go.
+ It is the modern, faster replacement for dirb/Wfuzz for directory enumeration, virtual-host discovery and GET/POST parameter fuzzing, and it can also be used for API fuzzing.
+ Filters based on status code, size, words and lines make cleanup of results simple.

## Basic Syntax
```bash
$ ffuf [options] -u <URL> -w <wordlist>
```

- Insert the keyword `FUZZ` in the URL anywhere you want to fuzz (default keyword).

## Commands
1. **Help command for ffuf:**
```bash
$ ffuf -h
```

2. **Directory brute force with filtered status codes:**
```bash
$ ffuf -u https://example.com/FUZZ -w /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt -mc 200,301
```

3. **Filter out noise (e.g all 404 pages that return size 125):**
```bash
$ ffuf -u https://example.com/FUZZ -w common.txt -fs 125
```

- `-fs`, `-fw`, `-fl` filter by size, words, lines; `-mc` matches, `fc` excludes status codes.

4. **File extension discovery:**
```bash
$ ffuf -u https://example.com/FUZZ -w common.txt -e .php,.html,.bak,.txt
```

5. **POST parameter fuzzing:**
```bash
$ ffuf -u https://example.com/login -X POST -d "username=FUZZ&password=foo" -w usernames.txt -mc 200
```

6. **Virtual host (subdomain) discovery via Host header:**
```bash
$ ffuf -u http://example.com -H "Host: FUZZ.example.com" -w subdomains-top1million-5000.txt -fs <size-of-default-page>
```

7. **Recurse bruteforcing subdirectories:**
```bash
$ ffuf -u https://example.com/FUZZ -w common.txt -recursion -recursion-depth 2
```

8. **Save results to files:**
```bash
$ ffuf -u https://example.com/FUZZ -w common.txt -of md -o results.md
```

## Notes
+ Wordlists: on Kali get SecLists at `/usr/share/seclists/` (`apt install seclists`).
+ On Arch install `ffuf` from pacman; uses multiple threads, `-t 40` sets thread count (default 40).
+ `-w /dev/null` plus a literal `FUZZ:key=value` for clever single-target / multiple-changes request reuse.
