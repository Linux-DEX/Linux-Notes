# Introduction
+ Redeye is a web-based, collaborative pentest support platform ("tracker + report in one") for running multiple engagements at once.
+ Separate server/host sessions coordinate findings and template data; testers are assigned requests so progress matches multi-person jobs.
+ Each project exposes endpoints for tasks, findings, and querying so you can automate updates as scans finish.
+ Kali ships helper scripts `redeye-start` / `redeye-stop` — a dashboard opens on a web port after start.

# Commands
1. **Start the Redeye service:**
```bash
$ redeye-start
```
+ Spin-up prints the URL, e.g. `https://<box>:9443` — open it in your browser.

2. **Create a new pentest project in the UI:** Projects → New → set scope/clients, then work from that workspace.

3. **Update tasks/findings via API for your scan runner:**
```bash
$ curl -k -X POST https://localhost:9443/api/findings -H "Authorization: Bearer $TOKEN" -d @finding.json
```
+ The exact schema lives in the project's docs, but the pattern of REST for findings is the automation hook.

4. **Stop everything when the session ends:**
```bash
$ redeye-stop
```

## Options (UI)
+ Web-client model: user role separation — admins, testers, reviewers all hitting the same project board.
+ Templates: define standard finding patterns once; each tester stamps findings from them for consistent report export.
+ Statuses/workflow: new → under testing → completed; handy for scrubbing what's left on a large scope.

## Notes
+ Install on Kali: `apt install redeye` under Tools→Reporting (helper script names depend on the Kali release; verify with `dpkg -L redeye`).
+ Arch: no strong package — run https://github.com/Ignite/Redeye-framework style upstream or use Dradis instead if the AUR vanishes.
+ Mind the model: unlike cherrytree (solo local file), Redeye wants a real server; run it inside your pentest VM only.
+ For the report phase: Redeye exports JSON/CSV-ish evidence rather than fancy docx; finish in Dradis or LibreOffice template.
+ If it fails to start, look at port contention (its web port vs anything else you run) and re-run `redeye-stop` followed by `redeye-start`.
