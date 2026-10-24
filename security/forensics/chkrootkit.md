# Introduction
+ chkrootkit is a lightweight, script-based rootkit detector for local Unix/Linux systems.
+ It checks system binaries for modification, looks for sniffer processes and hidden files, and greps for known rootkit signatures.
+ It can include tests for locally installed rootkits and known kernel module tools.
+ It is not a full malware scanner; check its report before treating any INFECTED line as confirmation.

# Commands
1. **Run all checks under root:**
```bash
$ sudo chkrootkit
```
+ Takes a minute or two; each test prints its status (NOT INFECTED / INFECTED / warnings).

2. **Quiet output for cron/alerting use:**
```bash
$ sudo chkrootkit -q
```
+ -q prints only suspicious results, suitable for scheduled jobs.

3. **Check a mounted disk image instead of the host:**
```bash
$ sudo chkrootkit -r /mnt/case
```
+ -r points the checks at an alternative root directory, useful in forensics.

## Options
+ *-q*      : quiet, show only concerns
+ *-x*      : expert mode, more detail on suspicious files
+ *-r <dir>* : use an alternative root directory

## Notes
+ On Kali: `apt install chkrootkit`.
+ On Arch: `sudo pacman -S chkrootkit`.
+ False positives happen (e.g. the packet-sniffer test flags legit processes); investigate each hit manually.
+ Pair it with rkhunter for a second opinion — see security/auditing/rkhunter.md in this repo.
+ For file-integrity baselining over time, use aide (security/auditing/aide.md) rather than ad-hoc scans.
