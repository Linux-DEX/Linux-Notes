# Introduction
+ Dradis is a self-hosted web portal for collaboration and report generation during penetration tests.
+ Multiple testers hit the same portal, dump named notes/evidence per host, and Dradis merges them into one findings list.
+ It imports tool output (Nmap, Nessus, Burp, Metasploit) so findings map into report-ready templates automatically.
+ Report export renders the whole tree into Word (docx)/HTML via Rails templates — the "pentest report assembly" step it's famous for.

# Commands
1. **Start the Dradis portal:**
```bash
$ dradis-start
```
+ Boots the Rails server; it prints the URL it's listening on (typically https://localhost:3004).

2. **Open it in your browser:**
```bash
$ xdg-open https://localhost:3004
```
+ First visit asks you to set a shared password for the engagement vault.

3. **Stop the portal when the engagement session is done:**
```bash
$ dradis-stop
```

4. **Import an Nmap scan into the current project:** Web UI: **Import tool run** → Nmap → XML output.

5. **Import a Metasploit db export the same way — keep everything in one project:**
```bash
$ msfrpcd &   # (optional) your framework instance
```
+ In Dradis: Import tool run → Metasploit XML.

6. **CLI-restart troubleshooting if it claims stale load:**
```bash
$ dradis-stop && dradis-start
```

## Options (UI)
+ Projects: one per engagement — separate trees, evidence, and reports per Project tab.
+ Branches = structure: create a branch per host, child notes per finding, template-driven issue conversion.
+ Uploads: drag evidence (screenshots, PCAPs, .txt logs) directly under a note on the portal.

## Notes
+ Install on Kali: preinstalled in kali-tools-reporting group or `apt install dradis`.
+ Arch: Ruby-heavy, no package — Docker is cleanly simpler: `docker run -d -p 3004:443 dradis/dradis-ce` (Dradis CE image).
+ It is NOT a vulnerability scanner; almost 100% of it is collating + report rendering.
+ Port 3004 is the default — change via `setup-plugins` or environment (`export PORT=4444` style) if it collides.
+ Solo use is still worthwhile: it doubles as an import filter CLI for messy scanner XML (Nessus→notes).
