# Introduction
+ BloodHound maps Active Directory relationships in a graph database and shows the shortest attack paths to your goals (DA, DC, gMSA secrets…).
+ Node, edge, and path analysis replaces hours of manual `PowerView`/LDAP digging — "how do I get from here to Domain Admin?" in one click.
+ Works with four collectors: SharpHound (C#, Windows), BloodHound.py / AzureHound (Python, Linux-friendly), and AzureHound for Azure/Entra ID.

# Commands
1. **Run the GUI (community/legacy edition):**
```bash
$ bloodhound
```
+ newer default is `bloodhound-ce` (Community Edition) with a web UI at http://localhost:8080.

2. **Collect everything from Linux with the Python collector:**
```bash
$ bloodhound-python -u user -p 'Passw0rd!' -d corp.local -ns 192.168.1.5 -c All
```
+ `-c` collections: All, Default, DCOnly, Group, LocalAdmin, Session, Trusts, ACL, ObjectProps, CARegistry, DCOM, RDP, PSRemote, Container, CertService.

3. **Limit the collection to reduce noise / speed it up:**
```bash
$ bloodhound-python -u user -p 'Passw0rd!' -d corp.local -ns 192.168.1.5 -c DCOnly
```

4. **SharpHound on a Windows target (PowerShell — collect.exe or .zip method):**
```bash
PS> Import-Module .\SharpHound.ps1
PS> Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\Temp\
```
+ old names used `sharphound.exe_running` style wrappers around the same collector flags.

5. **AzureHound (Azure / Entra ID data):**
```bash
$ azurehound list -j -u user@tenant.onmicrosoft.com -p 'Passw0rd!' -o az-output.json
```

6. **Ingest the collected data:**
```bash
+ open the BloodHound UI, log in with the neo4j credentials, and drop the .zip / .json files into the Upload Data screen
```
+ collectors output one zip per run; BloodHound parses and graphs it automatically.

7. **Ready-made queries — logged-in admins and shortest path to DA:**
```bash
+ use the prebuilt legend in the UI: "Shortest Path to High Value Targets", "Find all Domain Admins", "Find Kerberoastable Users"
```

## Options
+ *-u / -p*       : username / password for LDAP collection.
+ *-d*            : domain to enumerate.
+ *-ns*           : name server (DC IP) to query.
+ *-c*            : collection method(s), comma-separated.
+ *--zipfilename* : custom output filename for the ingest zip.

## Notes
+ On Kali: `apt install bloodhound` (ships GUI + neo4j deps; Kali also `apt install bloodhound-python`).
+ On Arch: install via AUR (`yay -S bloodhound-ce` or `bloodhound`; exact name may vary — install via AUR if unsure), plus `pip install bloodhound-ce` / `bloodhound-python` for collectors.
+ Start neo4j first (`neo4j start` or systemd unit) and change the default `neo4j/neo4j` password.
+ `-c DCOnly` + `--dns-tcp` is the stealthiest minimal collection; full `-c All` is loud in the DC logs.
+ Custom queries (e.g. "shortest paths to unconstrained delegation") often ship as community cypher packs.
