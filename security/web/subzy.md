# Introduction

+ Subzy is a subdomain takeover checker. It is written in Go.
+ A subdomain takeover occurs when a DNS record points to a service that a third party can claim.
+ Example: `shop.example.com` is a CNAME record to `shop.herokuapp.com`. The team deletes the Heroku app, but keeps the DNS record.
+ The DNS record is now dangling. An attacker can register the same app name on the provider. The provider then serves the attacker content on `shop.example.com`.
+ Subzy sends an HTTP request to each subdomain. It compares the answer with known fingerprints from the can-i-take-over-xyz project.
+ A match is a signal for manual validation. It is not proof of a takeover.

# How it works

```
  sub.example.com  --CNAME-->  shop.herokuapp.com
                                    |
                                    | app deleted
                                    v
                        provider page: "No such app"
                                    |
                                    | matches a fingerprint
                                    v
                          subzy reports: VULNERABLE
                                    |
                                    v
                     manual check: can you claim the name?
```

+ Subzy reads the response, not only the CNAME record. This method finds more cases than a CNAME-only check, and it makes fewer false positives.
+ Subzy reports three states: `VULNERABLE`, `NOT VULNERABLE`, and `HTTP ERROR`.

## The three parts of a takeover

```
 1. DNS record  --points to-->  2. unclaimed service  --serves-->  3. provider error page
    (dangling)                     (name is free)                  (fingerprint match)
```

+ All three parts must be true. If the record is not dangling, the subdomain is safe. If the provider does not let a new user claim the name, the subdomain is not exploitable.

# Commands

1. **Install:**
```bash
$ go install github.com/PentestPad/subzy@latest
```
+ The binary goes to `~/go/bin/subzy`. Add `~/go/bin` to `PATH`.

2. **Check one subdomain:**
```bash
$ subzy run --target shop.example.com
```

3. **Check a list of subdomains:**
```bash
$ subzy run --targets subs.txt
```
+ Make the list with a discovery tool first, for example `subfinder -d example.com -o subs.txt`.

4. **Show only the possible takeovers:**
```bash
$ subzy run --targets subs.txt --hide_fails
```

5. **Increase the speed:**
```bash
$ subzy run --targets subs.txt --concurrency 30 --timeout 15 --hide_fails
```

6. **Force HTTPS and keep only valid TLS:**
```bash
$ subzy run --targets subs.txt --https --verify_ssl
```

7. **Show the flags of your version:**
```bash
$ subzy run --help
```

## Options

+ `--target <name>` — one subdomain, or a comma-separated list.
+ `--targets <file>` — a file with one subdomain per line. Use this option or `--target`, not both.
+ `--concurrency <n>` — the number of parallel checks. The default is 10.
+ `--timeout <n>` — the HTTP timeout in seconds. The default is 10.
+ `--hide_fails` — show only the subdomains that can be vulnerable.
+ `--https` — use HTTPS when the target has no protocol.
+ `--verify_ssl` — skip targets with an invalid certificate.

## Validate a finding

+ A subzy match needs a manual check. Do these steps before you write a report:

1. Show the DNS record:
```bash
$ dig CNAME shop.example.com
```
2. Read the page and the HTTP status code:
```bash
$ curl -sS -i http://shop.example.com/
```
3. Find the fingerprint text in `can-i-take-over-xyz`. Make sure that the provider still permits a new claim of that name.
4. Claim the name only if the client approves the action. A claim changes a production asset.
5. Take a screenshot and save the time of each step.

## Fix

+ Remove the dangling DNS record, or claim the resource again.
+ Add a step to the offboarding procedure: when a team deletes a cloud service, the team must also delete the DNS record.
+ Monitor the DNS records of the domain for changes.

## Notes

+ Subzy checks only subdomains that answer with HTTP or HTTPS. A dangling record with no web service does not show a match.
+ Fingerprints become stale when a provider changes the error page. Check the project page after an update.
+ A `NOT VULNERABLE` result is not a full proof. The provider can change the behaviour later.
+ Combine subzy with the takeover templates of nuclei:
```bash
$ nuclei -l subs.txt -t http/takeovers/
```
+ Subzy is not in the default repositories of most distributions. Use `go install`, or check the AUR on Arch.
