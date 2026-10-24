# Introduction
+ Arjun is a Python tool that finds hidden HTTP GET/POST parameters by brute-forcing parameter names against an endpoint.
+ It can also detect JSON parameters, rate limits and error-based reflection on a single URL.
+ Useful when a web application ignores unknown parameters but reacts to a hidden one.

# Commands
1. **Find hidden parameters on an endpoint:**
```bash
$ arjun -u https://target.com/endpoint
```

2. **Choose the request method with =-m= (method):**
```bash
$ arjun -u https://target.com/endpoint -m POST
```

+ Valid values are `GET` (default), `POST` and `JSON`.

3. **Use a custom wordlist with =-w= (wordlist):**
```bash
$ arjun -u https://target.com/endpoint -w /usr/share/wordlists/parameters.txt
```

4. **Send an extra header with =--headers=:**
```bash
$ arjun -u https://target.com/endpoint --headers "X-Forwarded-For: 127.0.0.1"
```

5. **Parallelize with =-t= (threads) and save results with =-o=:**
```bash
$ arjun -u https://target.com/endpoint -t 30 -o found.json
```

# Options
+ *-u <url>*      : target URL to probe for hidden parameters.
+ *-m <method>*   : HTTP method to use (GET, POST or JSON).
+ *-w <file>*     : wordlist of candidate parameter names.
+ *-d <seconds>*  : delay between requests to dodge rate limiting.
+ *-t <threads>*  : number of concurrent requests.
+ *--headers*     : add custom HTTP headers to every request.
+ *-o <file>*     : write discovered parameters to a file.

## Notes
+ On Kali: `apt install arjun`.
+ On Arch: `yay -S arjun` (AUR) or `pipx install arjun`.
+ Start with the built-in default wordlist; larger lists only help when the defaults come up empty.
+ A burst of 403s usually means rate limiting — raise `-d` or lower `-t`.
+ Once a parameter is found, test it with other tools such as `security/web/sqlmap.md` or fuzzers like `security/web/wfuzz.md`.
