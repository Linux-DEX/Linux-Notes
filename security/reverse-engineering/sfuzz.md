# Introduction

+ sfuzz is a simple text/protocol fuzzer built around files describing a message format.
+ Supports TCP and UDP, driven by definition files with iteration range lists, and ships HTTP/SMTP-style protocol templates.
+ It ships with a `black-box/` directory full of protocol templates for easy target matching.
+ The fuzzer reads a configuration file line by line, replacing `%` delimiters with iterated payloads to discover server bugs (mostly buffer overflows).

# Commands

1. **Fuzz an HTTP server with the bundled template:**
```bash
$ sfuzz -T -P black-box/HTTP.fz -o MD -H 10.0.0.5 -p 80
```

2. **Run in output mode 1 and custom timeout:**
```bash
$ sfuzz -T -P fuzz.conf --output-mode 1 -H host -p 8080
```

3. **UDP fuzz against an SNMP-like service:**
```bash
$ sfuzz -U -P fuzz.conf -H 10.0.0.5 -p 161
```

4. **Write a custom protocol config:**
+ Each line in the config is one request template; `%` fields are replaced by fuzzed chunks.

## Options

+ `-T` / `-U`: transport protocol TCP or UDP.
+ `-P <file>`: protocol config file with the request templates.
+ `-H <host>` / `-p <port>`: target host and port.
+ `--output-mode N`: display style for the fuzz iterations.
+ `-D [n|r]`: delimiter controls (numeric or random payload delimiters).

## Notes

+ Install on Kali: `apt install sfuzz`.
+ Install on Arch: `yay -S sfuzz` from the AUR (small C binary, compiles clean).
+ Config files in `black-box/` are the quickest entry point; copy one and start editing.
+ Good pairing: run it alongside a network protocol fuzzer like SPIKE, and triage crashing server outputs afterwards.
+ Only fuzz on isolated lab boxes: request floods may crash or DoS real services.
