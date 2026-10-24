# Introduction
+ trufflehog is a secrets scanner that hunts real credentials in git repos, **filesystems, and Docker images** — and then *validates* each hit against the live service.
+ 800+ detectors (AWS keys, Slack tokens, private keys, GCP, Stripe, connection strings) with an unusual feature: post-discovery verification to kill false positives.
+ Handles everything from plain `git clone`-able URLs to deep git history scanning (deleted commits are its classic catch).
+ The natural complement to lint-style secret scanners — cross-ref the repo's [[security/auditing/gitleaks]] note for the always-on CI side.

# Commands
1. **Scan a whole git repo (history included):**
```bash
$ trufflehog git://github.com/target/repo
```
+ Finds secrets in current tree AND deleted/rewritten commits.

2. **Scan a local folder (works for non-git dumps too):**
```bash
$ trufflehog filesystem:// .
```
+ Any file under '.' is parsed and detectors run — config dumps, dotfiles, exports.

3. **Scan a Docker image before you ship it:**
```bash
$ trufflehog docker --image myapp:latest
```

4. **Only show *verified* (confirmed live) secrets — the pentest gold list:**
```bash
$ trufflehog git https://github.com/target/repo --only-verified
```

5. **Machine-readable output for pipeline/reporting:**
```bash
$ trufflehog git https://github.com/target/repo --json > findings.json
```

6. **Live org sweep across every accessible repo of the org:**
```bash
$ trufflehog github --org=target --token=$GITHUB_TOKEN
```

## Options
+ Types of source: `git` (URL), `github` (org/user automation), `filesystem://`, `docker`, `s3` (buckets).
+ `--only-verified` — print only secrets trufflehog confirmed with the actual service (huge noise cut).
+ `--json` / `--json-legacy` — JSON per finding on stdout for tool chaining.
+ `--exclude-paths FILE` — path regexes to skip (vendor/, node_modules/, fixtures).
+ `--max-depth N` — limit git history depth when repos are giant.

## Notes
+ Install on Kali: `apt install trufflehog` (single Go binary in recent Kali).
+ Arch: `yay -S trufflehog` (AUR) or download the release binary from GitHub releases.
+ Verified=true means the key literally worked — handle it as an incident, not a lint finding.
+ Compare/choose: gitleaks for fast commit-gating and pre-commit hooks; trufflehog for deep audits and validation. See [[security/auditing/gitleaks]].
