# Introduction

- **pspy** is a command-line tool that monitors Linux processes **without root** — perfect to catch running cron jobs, scripts, and one-shot secrets.
- It works by scanning `/proc` repeatedly (inotify-style) and printing command lines as they spawn — invisible to process auditing tools and logs.
- A LOCAL privesc and lateral-movement technique — a cron job may reveal a password, a script may pipe something sensitive, or an SUID helper may appear at a predictable time.
- Target: live **Linux** hosts (also very handy inside CTF boxes / docker namespace). Windows has no native pspy but the same trick works via `sysmon` or `cronwatch`.

# Commands

1. **Simplest run:**
```bash
$ ./pspy64
```
+ Prints every process that spawns — crons without root aggregation visible.

2. **Monitor a directory for a specific file trigger:**
```bash
$ ./pspy -r /tmp -p /home/user/private -i 1000
```
+ `-r` recycle paths; `-p` path set to scan; `-i` interval in ms scanning.

3. **Only watch cron jobs, no snapshot at startup:**
```bash
$ ./pspy64 -f -c
```

4. **Silent daemon-style run, log to file:**
```bash
$ nohup ./pspy64 > pspy.log 2>&1 &
```

## Options

+ `-r /path` — path specifically for a directory scan.
+ `-p /path` — scan files with specific pattern extensions.
+ `-i N` — poll interval in milliseconds (default 1000 ms = 1s).
+ `-f` — dump fully expanded command line (no more hidden commands).
+ `-c` — do not scan / do the startup inventory snapshot.
+ The binaries are shipped as `pspy32` / `pspy64` (static Go builds — no dependencies).

## Notes

- Install (Kali): pspy is **not** in apt — download the static binary from https://github.com/DominicBreuker/pspy (or `apt install procps` for a crude fallback).
- Install (Arch): rarely in AUR — `git clone` the repo and build the static Go binary, or just download the release.
- Run from your own user (not root) — that is the whole point!
- Best for Linux cron/proc auditing. For Windows there is `pspy` adapted from the Linux method via Sysmon Event ID 1 / Sysmon.

- `pspy` snapshots are useful on ALL systems — inside Docker containers, CI runners and low-profile boxes; small RAM footprint.

- Silent by default — no C2 traffic, just run locally to capture cron/password leaks in real time.
