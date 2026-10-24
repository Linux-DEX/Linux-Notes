# Introduction
+ GVM (Greenbone Vulnerability Management) is the modern name of the OpenVAS stack — a full, FOSS network vulnerability scanner and management layer.
+ The full pipeline: scanner daemons, a management layer, the Greenbone Security Assistant web UI (GSAD) on port 8000, and scheduled tasks.
+ You feed it target lists; it runs feeds-backed NASL tests (greenbone feeds, 150k+ NVTs) and produces serious CVE-grade reports.
+ Kali's helper scripts make the notoriously fussy setup nearly one-liners: `gvm-setup`, `gvm-start`, `gvm-stop`, `gvm-check-setup`.

# Commands
1. **One-time setup (builds the DB, downloads NVT feed, creates admin):**
```bash
$ sudo gvm-setup
```
+ Takes a long time on first run (feed sync); at the end it prints the admin password.

2. **Verify the install is coherent before starting:**
```bash
$ sudo gvm-check-setup
```
+ `It seems like your GVM->OpenVAS installation is OK.` is the green light.

3. **Start the whole stack (scanner + manager + web server):**
```bash
$ sudo gvm-start
```
+ Web UI at https://localhost:8000 (old releases: 9392).

4. **Browse and create your first scan task:**
```bash
$ xdg-open https://localhost:8000
```
+ Log in as admin → Scans → Tasks → Wizard → "Scan Host": give target IP → run "Full and fast" config on a small doc area.

5. **Stop everything:**
```bash
$ sudo gvm-stop
```

6. **Kick a feed refresh manually if reports seem stale:**
```bash
$ sudo greenbone-feed-sync
```

7. **Trigger a limited CLI scan for automation fans:**
```bash
$ gvm-cli tls --hostname localhost --xml "<get_version/>"
```

## Components briefly
+ **openvas-scanner** — probes hosts (runs NVTs); **gvmd** — task scheduling, result storage, credentials.
+ **gsad / GSA web UI** — your browser dashboard (port 8000); **gvm-cli** — scripting bridge for CI pipelines.

## Notes
+ Install on Kali: `apt install gvm` (metapackage pulls everything), then `sudo gvm-setup` — patience, it syncs a GB-scale feed.
+ Arch: openvas-scanner, gvmd and gsad pieces in AUR — full manual config, significantly more work than Kali.
+ First scan should be a 1-3 host target, not /24 — full scans with heavy configs crawl.
+ Don't scan machines you don't own — GVM is aggressive (deep probes); always scope it.
