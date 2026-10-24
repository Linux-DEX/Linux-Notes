# Introduction

- **SARA** (Security Auditor's Research Assistant) is a classic network vulnerability scanner evolution of SAINT/SATAN lineage.
- It probes remote hosts for a wide catalogue of known vulnerabilities and generates HTML-based reports.
- Old-school vibe: best for education / legacy audits; modern tools (OpenVAS, Nessus, nastier scripts) cover the same ground quickly.
- Feels closest to the classic SATAN/SAINT UI (HTML browsable results from scan results).

# Commands

1. **Scan a subnet with 8 concurrent threads:**
```bash
$ sara -c 8 -r 192.168.1.1/24
```
+ `-c N` concurrent processes; `-r` target range.

2. **Scan a single host, save results:**
```bash
$ sara -s target.com
```

3. **List results in the local HTML report:**
```bash
$ sara -g
```
+ Opens the built-in report/HTML on `127.0.0.1:<port>`.

4. **Force full-depth scan (light vs deep):**
```bash
$ sara -f -r 192.168.1.0/24
```

## Options

+ `-r TARGET` — range/host list to scan.
+ `-c N` — number of concurrent scan processes.
+ `-s HOST` — scan a single host, print summary to screen.
+ `-g` — start SARAgrep browser/HTML report server.
+ `-f` — force deep scan (level 3-like hard probes).

## Notes

- Install (Kali): `apt install sara` — very old, may need back-compat C build on modern glibc.
- Install (Arch): `yay -S sara` (AUR) — occasionally fails to build without legacy patches.
- Long-paused since ~2018; consider `openvas`/`nuclei`/`nikto` for modern coverage.
- Ideal for retro-CTF environments that still emulate old SATAN-style class reports.
- Alarming false positives are routine against hardened hosts — verify before writing findings.
- Respect the local law: traceroute-style/level-3 probes are flagged by modern IDS quickly.
