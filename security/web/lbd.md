# Introduction
+ lbd (load balancing detector) checks whether a domain uses DNS or HTTP load balancing.
+ It resolves the hostname repeatedly and compares the returned A records, then probes the web server with HTTP requests to spot mirrored or redistributed replies.
+ Good pre-check before brute-forcing: a load balanced target can serve inconsistent directory/status results.
+ It is a tiny Perl script, so the whole check finishes in a couple of seconds.

# Commands
1. **Check whether a domain is load balanced:**
```bash
$ lbd example.com
```

2. **Same check against another host:**
```bash
$ lbd scanme.nmap.org
```

3. **Treat the output as the input for your next recon step:**
```bash
$ lbd example.com | grep -i "found" > balanced.txt
```

## Notes
+ On Kali: `apt install lbd`.
+ On Arch: `yay -S lbd` (AUR) — it's a small perl script, easy to run from source too.
+ A hit usually means multiple A records or mirrored HTTP dates; cross-check with `dig` to see the resolved records.
+ "NOT found" doesn't always mean no load balancer — CDNs and single-node clusters can hide from this check.
+ Multiple A records can also just be DNS round-robin; compare with `dig +short <host>` several times to confirm.
+ Pair with `security/web/whatweb.md` for fingerprinting the same host under load.
+ Results on HTTPS-only hosts are unreliable, since the HTTP probes get redirected instead of coming from the servers themselves.
