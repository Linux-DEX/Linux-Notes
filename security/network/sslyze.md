# Introduction

- **sslyze** is a fast and flexible SSL/TLS analysis library + Python CLI from iSEC Partners (now Nabla).
- Checks certificates, protocol versions, cipher suites, compression (CRIME), renegotiation, and specific bugs (heartbleed, robot, etc.).
- Very fast — performs parallel scans of multiple connections at once.
- Ideal for auditing an HTTPS / SMTP-STARTTLS / LDAP-STARTTLS / XMPP service's TLS posture.

# Commands

1. **Cert info + compression check on a host:**
```bash
$ sslyze --certinfo --compression target.com:443
```

2. **Test specific protocol versions:**
```bash
$ sslyze --tls1_2 --tls1_3 target.com:443
```
+ Flags exist too for SSLv2/SSLv3/TLS1.0/1.1 checks (e.g. `--ssl2`, `--tls1_0`).

3. **Heartbleed + renegotiation scan:**
```bash
$ sslyze --heartbleed target.com:443
```
```bash
$ sslyze --renegotiation --renegotiate_secure target.com:443
```

4. **Full scan of every check:**
```bash
$ sslyze --standard target.com:443
```

5. **Feed multiple targets from a file:**
```bash
$ sslyze --targets_in targets.txt --certinfo
```

## Options

+ `--certinfo` — dump and validate the certificate chain.
+ `--compression` — test for CRIME-vulnerable compression.
+ `--tls1_2` / `--tls1_3` / `--ssl3` etc. — force specific protocol checks.
+ `--heartbleed` — test for CVE-2014-0160.
+ `--renegotiation` — insecure vs secure renegotiation tests.
+ `--target_in FILE` — batch targets; `--xml_out FILE` — save structured results.

## Notes

- Install (Kali): `apt install sslyze` or `pip install sslyze`.
- Install (Arch): `pacman -S python-sslyze` (community) or `pipx install sslyze`.
- Modern versions dropped some legacy flags — run `sslyze --help` to see current list.
- Pair with `testssl.sh` for a human-readable report; sslyze is faster for bulk sweeps.
- Note the capital flag spelling: `--targets_in` not `--target-in` in recent versions.
- Essential for automated CVE/Heartbleed sweeps of many hosts quickly.
