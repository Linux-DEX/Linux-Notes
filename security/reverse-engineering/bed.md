# Introduction

+ BED (Bruteforce Exploit Detector) is a protocol-aware fuzzer that sends overflow/format/liveness strings to network services.
+ Bundled modules for FTP, SMTP, IRC, SOAP, X11, HTTP, POP3, and IMAP - just tell it protocol and target.
+ Its bug classes are classic: buffer overflows, format strings, error responses triggered by malformed input.
+ One of the fastest tools to locate a crashing length range when facing a buffer-overflow CTF exercise.

# Commands

1. **Fuzz an FTP server:**
```bash
$ bed -s FTP -t 192.168.1.10 -p 21
```

2. **Fuzz SMTP, IMAP or SOAP:**
```bash
$ bed -s SMTP -t target.host -p 25
$ bed -s IMAP -t target.host -p 143
```

3. **Limit how long to run:**
```bash
$ bed -s FTP -t 192.168.1.10 -p 21 -o 60
```
+ `-o` overrides the default fuzz timing/iterations per check tab.

4. **Fuzz only specific cases after resuming:**
+ BED prints the test it dies on, so re-run with the correct starting index to resume and confirm the crash.

## Options

+ `-s <proto>`: choose module (FTP, SMTP, IRC, SOAP, HTTP, X11, POP3, IMAP).
+ `-t <host>`: target host/IP.
+ `-p <port>`: target port.
+ `-o N`: number of seconds for a single fuzzing (or timing) run.

## Notes

+ Install on Kali: `apt install bed`.
+ Install on Arch: `yay -S bed-fuzzer` style AUR package, or compile the upstream perl script.
+ Always monitor the target process (debugger or `tail /var/log`) in a second terminal to catch precise crash info.
+ BED stops automatically when the server dies - the "nice" way to find a length offset.
+ Modern target stack? Prefer AFL++ or boofuzz, but BED is great at hitting classic protocol servers in CTFs.
