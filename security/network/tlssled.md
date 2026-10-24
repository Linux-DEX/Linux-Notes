# Introduction

- **TLSSLed** is a shell script (by Carlos Perez) that automates SSL/TLS security checks for a target HTTPS service.
- Internally it leverages **openssl** and **sslscan** plus a bit of nmap to produce a step-by-step human-readable report.
- Checks supported protocols/ciphers, weak ciphers (NULL/EXPORT/LOW), cert validity, self-signed, MD5 signatures, and so on.
- Quick, older tool — for serious audits consider combining with testssl.sh or sslyze.

# Commands

1. **Basic run on a domain:**
```bash
$ tlssled target.com 443
```
+ Prompts you with a menu and prints a staged report as it runs.

2. **Non-interactive run with all output logged:**
```bash
$ tlssled 192.168.1.10 443 2>&1 | tee tlssled.log
```

3. **Underlying manual equivalent for cert check:**
```bash
$ echo | openssl s_client -connect target.com:443 -showcerts 2>/dev/null | openssl x509 -text -noout
```

## Options

+ Argument 1 — target host or IP.
+ Argument 2 — TCP port running TLS/SSL.
+ Optional 3rd arg — custom ports file / output mode (tool version dependent); otherwise runs interactively.
+ The script auto-detects sslscan; ensure both `openssl` and `sslscan` are in PATH.

## Notes

- Install (Kali): `apt install tlssled` (preinstalled) — it's a Kali shell script.
- Install (Arch): manual install from the original Google-Code/CarlosPerez GitHub repo — copy to `/usr/bin` and `chmod +x`.
- Needs `sslscan` and `openssl s_client` working — `apt install sslscan`.
- Old tool (last updated until ~2015) — misses modern TLS1.3 only checks.
- Great for quick triage of legacy SSL2/SSL3 services still running on older appliances.
- For exhaustive modern checks, prefer `testssl.sh` or `sslyze --standard`.
