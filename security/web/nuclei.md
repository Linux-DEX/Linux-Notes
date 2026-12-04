# Introduction

+ Nuclei is a template-based vulnerability scanner from ProjectDiscovery. It is written in Go.
+ A template is a YAML file. It holds a request, a matcher, and metadata.
+ Nuclei sends the request to each target and compares the answer with the matcher. A match is a finding.
+ The community repository (`nuclei-templates`) has thousands of checks: CVEs, default logins, exposed panels, misconfigurations, takeovers, and DNS records.
+ Nuclei is fast because it sends only the requests of the selected templates. It does not crawl a site by itself.
+ Use nuclei only on targets in your authorized scope.

# How it works

```
 Templates (YAML)                Targets
+------------------+      +-------------------+
| id: CVE-2021-... |      | https://a.example |
| requests: ...    |      | 10.0.0.5          |
| matchers: ...    |      +---------+---------+
+--------+---------+                |
         |                          |
         +------------+-------------+
                      v
             +------------------+
             |  nuclei engine   |  <-- filters: severity, tags, type
             +--------+---------+
                      |
          match  -----+-----  no match
             |                 |
             v                 v
         finding            no output
```

+ The engine runs each template against each target. The engine applies the filters before it sends a request. A template without a match gives no output.
+ Nuclei keeps the templates on disk. Run `-update-templates` to get the current set.

## Template parts

```
id: CVE-2021-41773
info:
  name: Apache Path Traversal
  severity: high
  tags: cve,apache,lfi
http:
  - method: GET
    path: ["{{BaseURL}}/cgi-bin/.%2e/.%2e/etc/passwd"]
    matchers:
      - type: regex
        regex: ["root:.*:0:0:"]
```

+ `id` is the template name. `info` gives the severity and the tags for the filters. `http` holds the request. `matchers` holds the test for a match.
+ A template can use the protocols `http`, `dns`, `tcp`, `ssl`, `headless`, `file`, `code`, and `javascript`.
+ `{{BaseURL}}` is a variable. Nuclei fills it with the target for each run.

# Commands

1. **Install the templates and check the version:**
```bash
$ nuclei -version
$ nuclei -update-templates
```
+ Templates go to `~/nuclei-templates/`.

2. **Scan one target with the default templates:**
```bash
$ nuclei -u https://target.example
```

3. **Scan a list and save the findings:**
```bash
$ nuclei -l urls.txt -o findings.txt
```
+ Use `-im burp` for a Burp XML export. Use `-im openapi` for an OpenAPI file.

4. **Limit the run to the important findings:**
```bash
$ nuclei -l urls.txt -severity critical,high -tags cve,rce -o findings.txt
```

5. **Set the speed:**
```bash
$ nuclei -l urls.txt -rl 50 -c 25 -timeout 10
```
+ `-rl 50` is a maximum of 50 requests in one second. The default is 150.

6. **Save machine-readable output:**
```bash
$ nuclei -l urls.txt -jsonl -o findings.jsonl
```

7. **Automatic scan (technology detection to matching tags):**
```bash
$ nuclei -u https://target.example -as
```

8. **Test the parameters for injection (DAST templates):**
```bash
$ nuclei -u 'https://target.example/?q=FUZZ' -dast
```
+ DAST templates put payloads in the parameters. This mode makes more requests and can change data. Use it only with permission.

9. **Check a template before you use it:**
```bash
$ nuclei -validate -t my-template.yaml
$ nuclei -t my-template.yaml -u https://target.example -debug
```

10. **List the templates that the filters select:**
```bash
$ nuclei -tags cve -severity high,critical -tl
$ nuclei -tgl
```

11. **Run a workflow (a set of templates in a set order):**
```bash
$ nuclei -l urls.txt -w workflows/cve.yaml
```

## Options

+ `-u, -target` — one target. Use the flag again or a comma for more targets.
+ `-l, -list` — a file with one target for each line.
+ `-im, -input-mode` — the input format: `list`, `burp`, `jsonl`, `yaml`, `openapi`, `swagger`.
+ `-t, -templates` — a template file or a directory.
+ `-w, -workflows` — a workflow file or a directory.
+ `-severity` — the severities to run: `info`, `low`, `medium`, `high`, `critical`.
+ `-tags` / `-etags` — include or exclude templates by tag.
+ `-as, -automatic-scan` — detect the technology and run the matching tags.
+ `-dast` — run only the DAST templates.
+ `-rl, -rate-limit` — maximum requests in one second. The default is 150.
+ `-c, -concurrency` — the number of templates that run at the same time.
+ `-o, -output` — the output file.
+ `-jsonl` — one JSON object for each line.
+ `-stats` — show the progress and the request counters.
+ `-silent` — show only the findings.
+ `-validate` — check the syntax of a template.
+ `-tl` — list the templates that match the filters. `-tgl` lists the tags.
+ `-update-templates` — get the current official templates.

## Notes

+ Kali: `apt install nuclei`. Arch: `pacman -S nuclei`, or `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest`.
+ Update the templates after each install. The templates change daily.
+ `-severity critical,high` is normal for the first pass. A full run with all templates is slow and makes much noise.
+ A finding is a signal. Check each high finding by hand before you write a report.
+ Keep `-rl` low on a production target. A scan can cause an outage.
+ `-dast` and `-fuzz` make many requests. Set a limit when the scope is small.
+ Combine nuclei with a subdomain tool (`security/osint/subfinder.md`) to make the input list for `-l`.
