# Introduction
+ gitxray audits public git accounts and repos to surface facts authors don't look at: relisted commit metadata, deleted authors, name/email interchange, ghost activity.
+ It "x-rays" commit history and Pull requests for hidden contacts: last real author identity, contributors that vanished, sign-off info.
+ It fits reconnaissance: instead of guessing a company's developer aliases, read who actually wrote what.
+ Can take a repo URL or a user account as startup point, then crawls to people/repo info without authentication thanks to public GitHub API access.

# Commands
1. **X-ray a single repository:**
```bash
$ gitxray -r https://github.com/target/awesome-repo name
```
+ Prints contributors, past authors changed (ahead), commits metadata histogram.

2. **X-ray a whole GitHub account (all repos owned by that user):**
```bash
$ gitxray -a https://github.com/target-username
```
+ Rolls up multiple repos so organization-level details (same mail, cowork teams) become visible.

3. **X-ray a pull review / comment thread — mine deeper contributor data:**
```bash
$ gitxray -r https://github.com/target/repo -o full
```
+ Greater output (filter flag) that lists each issue timeline, review chain, contributors per file.

4. **Look up a single person account the tool crawled:**
```bash
$ gitxray -u https://github.com/some-contributor
```
+ Print people info (email-shards from commits, affiliations) for that profile.

5. **Export the findings to a file for the report:**
```bash
$ gitxray -r https://github.com/target/repo -o out.csv
```
+ Then paste into cherrytree (see its note) — dev history as rep organizable evidence.

## Options
+ `-r URL` — target a repository (requires the full https://github.com/org/repo path).
+ `-a URL` — target a GitHub account (all owned repos rolled).
+ `-u URL` — target a user profile directly ("people" data).
+ `-o FILE` — dump an exportable report file at the end of the run.
+ GitHub token via env var (GITHUB_TOKEN) is optional but lifts anonymous rate limits.

## Notes
+ Install on Kali: `apt install python3-gitxray` or `apt install gitxray` (in kali-tools-auditing / reconnaissance metapackage group; name varied over releases).
+ Arch: `yay -S gitxray` or `pipx install gitxray` — it's a pure-Python CLI, so pipx works everywhere.
+ Rate limits: with no token you get API-throttled on big repos — set `export GITHUB_TOKEN=ghp_...` (read-only scope is enough).
+ Golden OSINT: commit emails frequently show personal gmail/work address pairs — is the "hidden contacts" finding to actually flag.
+ Cross-reference: pair with [[security/auditing/trufflehog]] for the data-loot (secrets) half of repo audit; gitxray covers the people/history half.
