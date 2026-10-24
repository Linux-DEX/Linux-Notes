# Introduction
+ Tinja is a scanner for "URL trickery" — client-side URL confusion bugs caused by inconsistent URL parsing.
+ It probes how target apps handle malformed URLs (origin confusion, absolute vs relative path tricks) and reports when a browser/server would end up on a different origin than expected.
+ Input is a wordlist/file of URLs, so it's typically the last recon step after enumeration.

# Commands
1. **Scan a list of URLs:**
```bash
$ tinja -w urls.txt
```

2. **Verbose output:**
```bash
$ tinja -w urls.txt -v
```

3. **Write results to a file:**
```bash
$ tinja -w urls.txt -o tricks.txt
```

4. **Chain it with host discovery:**
```bash
$ httpx -l subs.txt -silent | tee live.txt && tinja -w live.txt
```

# Options
+ *-w <file>*  : input file with one URL per line.
+ *-o <file>*  : write the findings to a file.
+ *-v*         : verbose mode (prints each probe sent).

## Notes
+ Not packaged in Kali or Arch repos — install from the project's GitHub repo (it's a Go tool, so `go install`/`go build` from the release source applies).
+ URL trickery findings are exploitation-adjacent; validate each one manually in a real browser before reporting.
+ Related groundwork: how parsers disagree is documented in James Kettle's URL parsing research, which tinja-style tools are based on.
+ Pair with `security/web/wafw00f.md` first — WAFs often normalize strange URLs and skew results.
