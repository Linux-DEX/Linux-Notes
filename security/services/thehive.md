# Introduction
+ TheHive is an open-source collaborative **SOC / Security Incident Response Platform** — think "Jira for incident response".
+ Multiple analysts work cases together: alerts arrive (from your SIEM or elastic), become cases, get tasks assignable per analyst, plus observables tagging and a timeline.
+ Observables (IPs, hashes, domains) get enriched and correlated (maxmind MISP feeds, VirusTotal, Cortex analyzers) and it writes full forensic timelines.
+ Kali packages it as a local web service with `thehive-start` / `thehive-stop`; after start it serves the web UI on **port 9000**.

# Commands
1. **Start TheHive:**
```bash
$ sudo thehive-start
```
+ First boot can take a while (it initializes its storage backend — ElasticSearch/Cassandra/PGSQL depending on the version).

2. **Open the web UI:**
```bash
$ xdg-open http://localhost:9000
```
+ Default org: `default`; first run prompts to set the admin account.

3. **Stop it:**
```bash
$ sudo thehive-stop
```

4. **Create a case via API (scriptable!) — the automation backbone:**
```bash
$ curl -s -H "Authorization: Bearer $HIVE_KEY" -H 'Content-Type: application/json' \
    -X POST http://localhost:9000/api/case -d '{"title":"Phishing 2026-10-24","tlp":"amber","description":"todo"}'
```

5. **Push an alert from a SIEM-like source into the triage queue:**
```bash
$ curl -s -H "Authorization: Bearer $HIVE_KEY" -H 'Content-Type: application/json' \
    -X POST http://localhost:9000/api/alert -d '{"title":"IDS hit","type":"external","source":"my-ids","severity":2}'
```
+ Alerts wait in the "Alerts" tab until an analyst promotes them into cases.

6. **Query for templated case lists (for your own dashboards):**
```bash
$ curl -s -H "Authorization: Bearer $HIVE_KEY" "http://localhost:9000/api/case/_search?range=all" -X POST -H "Content-Type: application/json" -d '{"query":{}}'
```

## Core concepts
+ **Case → Task → Log** hierarchy — mirror the real SOC workflow (analyse → contain → erad).
+ **Observables** — IOCs attached to cases; push them into MISP for network-wide tagging.
+ **Dashboard/Timeline** — management chart per case for customers and your weekly report.

## Notes
+ Install on Kali: `apt install thehive` (or use official `apt` repositories from StrangeBee).
+ Arch: no package — official Docker Compose route is the intended deployment, incl. `docker compose up` with Cassandra+ES+MinIO images.
+ TheHive 5 is API-key authenticated (older 3/4 sessions worked silently) — store $HIVE_KEY per analyst in your shell profile.
+ Pair with **Cortex** (same family, auto "analyzers" spine) for automated observable enrichment out-of-the-box.
+ Port 9000 is only accessible locally by default — when exposing remote teams, auth via TLS-reverse proxy (nginx) or the reported ports differ per install.
