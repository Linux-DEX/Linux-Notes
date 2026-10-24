# Introduction
+ ssldump is an SSLv3/TLS decoder that can display handshake details and (with keys) plaintext.
+ Shows certificate info, cipher negotiation, and record-layer contents as traffic passes by.
+ Legacy tool — still handy for teaching TLS structure and for lab traffic without TLS 1.3 behaviors.
+ Attach a BPF filter for port 443 and it decodes only TLS flows.

# Commands
1. **Decode TLS traffic live on an interface:**
```bash
$ sudo ssldump -i eth0 port 443
```
+ Prints handshake messages, certificates, and record metadata in real time.

2. **Analyze a pcap dump offline:**
```bash
$ ssldump -r capture.pcap port 443
```

3. **Decrypt sessions when you have the server private key (older RSA key exchange):**
```bash
$ sudo ssldump -i eth0 port 443 -k server.pem
```
+ Only works for RSA key-exchange ciphersuites and (EC)DHE with session keys in an extended way.

4. **Suppress certificate dumps and show only plaintext/records:**
```bash
$ sudo ssldump -i eth0 -d port 443
```

5. **Capture your own private lab traffic to a file first, then decode:**
```bash
$ sudo tcpdump -i eth0 -w ssl.pcap port 443
$ ssldump -r ssl.pcap
```

## Options
+ `-i IFACE` — live capture interface.
+ `-r FILE` — read packets from a pcap/pcapng dump.
+ `-k KEYFILE` — load an RSA private key for decryption attempts.
+ `-d` — dump more record/application data detail.
+ `-a` — print all record contents; `-A` — print certificate details.

## Notes
+ Install on Kali: `apt install ssldump`.
+ Arch: not always in official repos — `yay -S ssldump` or build from source (the old sourceball still compiles).
+ Modern TLS 1.2+/1.3 with (EC)DHE and PFS ciphers cannot be decrypted with just the server key — expect blanks.
+ For real MITM decryption use sslsplit or mitmproxy instead — they sit in the path legitimately.
+ Long-hello, many-record flows get noisy fast; tighten filters (e.g. add `and host X`) before decoding.
