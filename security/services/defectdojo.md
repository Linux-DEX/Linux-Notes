# Introduction
+ DefectDojo is an open-source vulnerability management platform ("the DevSecOps appsec dashboard") — ingest, dedup, triage, and report findings.
+ The unique bit is **pipeline-grade scanner import**: 150+ parsers for Nmap, Burp, Semgrep, Trivy, Bandit, Dependabot, etc., turning heterogeneous XML/JSON into one finding model.
+ Built for collaboration: multiple products/engagements, access control, Jira integration, SLA metrics, metrics dashboards.
+ Kali ships it as a local service with `defectdojo-start` / `defectdojo-stop` helpers running the web UI on **port 8000**.

# Commands
1. **Start DefectDojo (Kali helper — initializes db & web server):**
```bash
$ sudo defectdojo-start
```
+ First run creates the admin user or prints tmp credentials — note them.

2. **Browse the web UI:**
```bash
$ xdg-open http://localhost:8000
```

3. **Stop the stack:**
```bash
$ sudo defectdojo-stop
```

4. **Import a scan result (Web UI child test):**
```bash
# UI Flow: Product → Engagement → Import Scan Results → choose parser (e.g. "Nikto Scan") → upload nikto.xml
```
+ Same flow works with nmap.xml, burp.json, trivy.json, gitleaks.json, semgrep.json.

5. **Upload via REST API for CI automation:**
```bash
$ curl -X POST http://localhost:8000/api/v2/import-scan/ \
    -H "Authorization: Token $DOJO_TOKEN" \
    -F "product_name_in_engagement=1" -F "engagement_name=Q3" -F "scan_type=Semgrep JSON Report" -F "file=@semgrep.json"
```

6. **Dedup check — repeated scanner findings collapse automatically** once tagged the same cwe/endpoint/title:
```bash
$ curl "http://localhost:8000/api/v2/findings/?active=true&dedupe=true" -H "Authorization: Token $DOJO_TOKEN"
```

## Core concepts
+ Hierarchy: **Product → Engagement (test cycle) → Test → Findings** — map this to your client org before importing.
+ Finding states: active/verified/mitigated + severity; SLA timers and risk acceptance flags for triage.
+ Metrics & reports: per-product and per-engagement chart pages, exportable PDFs for the client.

## Notes
+ Install on Kali: `apt install defectdojo` (start/stop helpers included) — memory-hungry, give the VM 4 GB+.
+ Arch: no package; the supported path is Docker Compose — `git clone` https://github.com/DefectDojo/django-DefectDojo then follow `ct.sh`.
+ Credential setup is the classic stumbling block — clear instructions in `/usr/share/defectdojo/` README after Kali install.
+ Pairing pattern: nightly CI — run scanners → upload to DefectDojo → periodic report generation for the customer meeting.
+ Port 8000 default; change with `--port` in the helper or behind an nginx proxy with TLS.
