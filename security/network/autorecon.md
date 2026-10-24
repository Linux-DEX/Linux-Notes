# Introduction

- **autorecon** is a multi-threaded network reconnaissance tool that automates enumeration of services on one or many targets.
- It wraps **nmap** plus targeted enumeration scripts (curl, nmap scripts, nikto, smbclient, enum4linux, etc.) per discovered service.
- Results are written into a clean directory tree (`results/_handbook`, `results/_notes`, per-host folders) making report writing easy.
- Widely used for OSCP-style labs; very tolerant of many hosts/subnets.

# Commands

1. **Scan a single target:**
```bash
$ sudo autorecon target.com
```
+ Output lands in `./results/`, per-host directories with `*nmap.txt`, scan logs, and findings.

2. **Increase concurrent scan counts for many hosts:**
```bash
$ sudo autorecon -ct 10 -st 30 192.168.0.0/24
```
+ `-ct` concurrent target-level scans, `-st` concurrent service scans.

3. **Single port / limit port ranges:**
```bash
$ sudo autorecon -p 80,443 --only-scans-dir 10.10.10.5
```

4. **Watch progress live:**
```bash
$ watch -n 10 "ls -R results/"
```

5. **Review discovered services:**
```bash
$ cat results/target.com/tcp_80_http_nmap.txt
```

## Options

+ `-o DIR` — output directory (default `./results`).
+ `-c N` — max concurrent scans overall; `-ct N` and `-st N` split target/service.
+ `--force-scans` — run all service scans even if nmap reports nothing.
+ `--only-scans-dir` — skip generating the report markdown.
+ `--heartbeat N` — print progress status every N seconds.

## Notes

- Install (Kali): `apt install seclists && pipx install autorecon` (Kali package: `apt install autorecon` also works on recent Kali).
- Install (Arch): `yay -S autorecon` or `pipx install autorecon`.
- Use `sudo` — most service scripts need raw sockets / privileged access.
- Check `results/_notes/` for auto-written service notes before writing your own.
- Long runs on /16 networks can take hours; tune `-ct`/`-st` for machine size.
