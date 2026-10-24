# Introduction

- **swaks** ("Swiss Army Knife SMTP") is the go-to CLI for hand-crafted SMTP conversations — send test messages, test authentication, STARTTLS, relaying, and more.
- Every transaction is shown verbosely, making it ideal for testing mail flow rules (greylisting, RBLs, SPF, auth) and debugging.
- Can test almost any branch of SMTP: AUTH LOGIN/PLAIN/CRAM-MD5, STARTTLS, BDAT/chunking, VRFY, ETRN, DSN.
- Cross-platform — a single Perl/Go binary with literally no dependencies.

# Commands

1. **Send a simple test message:**
```bash
$ swaks --to test@host.com
```
+ Probes swaks' default envelope config (tries sending to the MX of `test@host.com`).

2. **Full test with authenticated FROM and DROP after RCPT:**
```bash
$ swaks --to test@host.com --auth --from my@me.com --quit-after RCPT
```
+ `--quit-after RCPT` stops the transaction right after the RCPT response — perfect for relay tests without actually delivering.

3. **Test SMTP STARTTLS:**
```bash
$ swaks --to admin@host.com --tls
```

4. **Test sending via specific port + authentication user/pass, save log:**
```bash
$ swaks --to x@host.com --from me@myhost.com --server mail.target.com:587 --auth LOGIN --auth-user user --auth-password pass --port 587
```

5. **Test multiple recipient types:**
```bash
$ swaks --to a@target.com --cc b@target.com --bcc c@target.com
```

## Options

+ `--to`, `--from` — envelope addresses.
+ `--server HOST:PORT` — force an explicit mail server rather than MX lookup.
+ `--auth [MECH]` — enable AUTH (LOGIN / PLAIN / CRAM-MD5 / DIGEST-MD5); solo builders per mechanism — see `--auth-*`.
+ `--quit-after STAGE` — stop the transaction at a stage (HELO/RCPT/DATA).
+ `--tls` / `--tlsc`, `--port N`, `--h-elo NAME`, `--silent`, `--dump-mail`, `--pipe CMD`.

## Notes

- Install (Kali): `apt install swaks` (preinstalled).
- Install (Arch): `pacman -S swaks` (community repo) or `yay -S swaksperl` AUR flavour.
- Extremely verbose debug output — perfect for reading SMTP transactions live.
- Use `--dump-mail` to inspect crafted body/headers without buying a test account.
- Perfect complement to `smtp-user-enum` and `mxcheck` for a full audit workflow.
- Include `--h-elo` to match legit client HELO/EHLO and avoid being blocked by rDNS checks.
