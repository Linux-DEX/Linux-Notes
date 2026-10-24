# Introduction

+ siege is an HTTP load testing and benchmarking tool, not a malware DoS tool.
+ Sends real HTTP requests with configurable concurrency to measure throughput, latency, and failure rates.
+ Useful for capacity benchmarks, API hammering, and stress tests of a single endpoint.
+ Supports multiple URLs (from a file), basic auth, cookies, and keepalive.

# Commands

1. **Run a 100-concurrent load for 5 minutes:**
```bash
$ siege -c 100 -t 5M http://target
```

2. **Benchmark with a fixed number of repetitions:**
```bash
$ siege -c 10 -r 20 http://target/page
```

3. **Test a list of URLs from a file:**
```bash
$ siege -c 50 -f urls.txt
```
+ Config holds the file path if you set `file = urls.txt` in ~/.siegerc.

4. **Use a header and basic auth:**
```bash
$ siege -c 20 http://target/api -H "X-Api-Key: xxxx" -u admin:password
```

5. **Run in internet mode with random URLs from a file:**
```bash
$ siege -c 10 -i -f urls.txt -T 10
```

## Options

+ `-c N` — number of concurrent users.
+ `-t TIME` — duration (S/M/H suffix).
+ `-r N` — repetitions per user.
+ `-f file` — URL file.
+ `-H "header"` — add a request header.
+ `-u user:pass` — basic auth.
+ `-i` — internet mode (random URLs).
+ `-g` — GET a single URL and dump headers (debug).

## Notes

+ Safety: siege is for load testing / benchmarking, not for knocking a service offline.
+ Requires an `~/.siegerc` config (generate with `siege.config`); defaults work otherwise.
+ Sample stats include Transaction rate, Availability, Concurrency, and Best/Worst times.
+ On Kali: `apt install siege`.
+ On Arch: `pacman -S siege` (in extra).
+ Pairs well with other HTTP benching tools (ab, wrk, hey) for cross-verification.
