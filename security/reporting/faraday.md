# Introduction
+ Faraday is a "pentest IDE" — a collaborative platform where every tool run (Nmap, Metasploit, w3af, SQLMap) becomes a normalized vulnerability workspace entry.
+ Architecture: a REST API server + multi-client GUIs (GTK or web) talking to it; built for concurrent multi-pentester dashboards.
+ Its star feature is tool import: feed raw log/xml/csv files or pipe live tool runs and Faraday infers hosts/services/findings automatically.
+ Kali ships it as python-faraday with faraday-start/stop helpers to spin the server + client as a unit.

# Commands
1. **Start the Faraday server + GTK client suite (Kali helper script):**
```bash
$ faraday-start
```
+ Prints the web API URL and launches the desktop client connected to it.

2. **Headless/lightweight: run only the server (web side):**
```bash
$ faraday-server
```
+ Then browse http://localhost:5985 to use the web UI client.

3. **Import an Nmap scan into your active workspace (server-side API):**
```bash
$ curl -X POST http://localhost:5985/_api/v2/ws/nmap/upload ... -F file=@scan.xml
```
+ Or simpler via client: File → Import → Nmap XML.

4. **Pipe a live tool run into Faraday with the shell plugin wrapper:**
```bash
$ faraday-manage search nmap   # locate the plugin id
$ nmap -A -Pn --webxml_target | faraday-manage run nmap
```
+ Concept: run any supported tool through the dispatcher and findings auto-materialize.

5. **Stop the stack when done:**
```bash
$ faraday-stop
```

6. **Export the workspace findings for the report phase:**
```bash
$ faraday-manage export --path /tmp/acme-reports
```
+ Produces structured files (CVE summaries, hosts-latest.json) for cherrytree/dradis ingestion.

## Options
+ faraday-start/stop — top-level Kali service wrappers (server + client lifecycle).
+ faraday-server — REST API, default port 5985 (web UI on same if enabled).
+ Workspaces (`--ws`): segregate engagements; each has its own hosts/ vulnerabilities/ credentials trees.
+ faraday-client — stand-alone GTK only, useful when the server runs on a different box.

## Notes
+ Install on Kali: `apt install python-faraday` (drags in the full stack); some versions require `faraday-setup` on first run.
+ Arch: `yay -S faraday` (AUR) — or via Docker `docker run -d -p 5985:5985 faradaysec/faraday`.
+ Multi-user: have coworkers connect to the same server address — assigned findings show up live in their client.
+ It complements (not replaces) reporting portals: pipeline Faraday → export → paste into cherrytree or Dradis report.
+ Ports: server 5985 is the API; legacy versions also open a scheduler/CouchDB port — firewall appropriately.
