# Introduction

+ WitnessMe is a web inventory tool. It is inspired by EyeWitness.
+ It drives a headless browser (Pyppeteer/Chrome) to take screenshots of web pages. It records the server headers and the page title.
+ It has two modes: `screenshot` (screenshots and headers) and `grab` (scrape page content with XPath or list links).
+ It accepts many target forms: a URL, an IP address, an IP range, a CIDR, an Nmap XML file, a Nessus file, a file with URLs or IPs, or standard input.
+ It stores each scan in a folder with a SQLite database and the screenshots.
+ Tools that come with it:
  - `witnessme` — the main CLI.
  - `wmdb` — browse the scan database and generate HTML or CSV reports.
  - `wmapi` — a small REST API to schedule and monitor scans.
+ Use it only on systems that you own, or that you have written permission to test.

# How it works

```
 targets (URL / IP / CIDR / Nmap XML / Nessus / file / stdin)
   |
   v
 witnessme screenshot  ---> headless browser (Pyppeteer)  ---> screenshots + headers + SQLite DB
   |                                                              |
   |                                                              +--> wmdb <scan-folder>/  (browse, report)
   |                                                              +--> wmapi  (REST API)
   v
 scan folder in the current directory: screenshots, database, page data
```

+ For an IP address, range, or CIDR, WitnessMe tries HTTP and HTTPS on ports 80, 8080, 443, and 8443 by default. Use `-p` to change the ports.
+ Each run creates a new folder in the current directory. The folder name starts with `scan_` and includes the date and time.
+ High thread values use much RAM, because each thread opens a browser tab.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install witnessme
```
+ The package provides `witnessme`, `wmapi`, and `wmdb`.

2. **Show the help:**
```bash
$ witnessme -h
$ witnessme screenshot -h
$ witnessme grab -h
```

3. **Screenshot one URL:**
```bash
$ witnessme screenshot https://example.com
```

4. **Screenshot a network range and a list of hosts:**
```bash
$ witnessme screenshot 192.168.1.0/24 192.168.1.10-20 https://example.com
```

5. **Screenshot hosts from Nmap and Nessus files:**
```bash
$ witnessme screenshot ~/scan.xml ~/report.nessus
```
+ WitnessMe detects the file type by the extension. Use `.xml` for Nmap output and `.nessus` for Nessus output.

6. **Screenshot a list from a file or standard input:**
```bash
$ witnessme screenshot ~/urls.txt
$ cat ~/urls.txt | witnessme screenshot -
```

7. **Scan custom ports on a CIDR:**
```bash
$ witnessme screenshot -p 80 443 8000 8080 192.168.1.0/24
```

8. **Limit the threads and the timeout:**
```bash
$ witnessme --threads 5 --timeout 20 screenshot 192.168.1.0/24
```
+ The default is 15 threads and a 15-second timeout. A lower thread count uses less RAM.

9. **Grab all links from a page:**
```bash
$ witnessme grab -l https://example.com
```

10. **Grab content with an XPath:**
```bash
$ witnessme grab -x '//a/@href' https://example.com
```

11. **Browse the scan database:**
```bash
$ wmdb scan_2026_01_15_120000/
```
+ Inside `wmdb`, use the `servers` and `hosts` commands to list the results. Use `generate_report` to make an HTML report, or a CSV report with the CSV option.

12. **Start the REST API:**
```bash
$ wmapi
$ wmapi 127.0.0.1 8000
```
+ The default bind address is `127.0.0.1:8000`. Do not expose it on a public interface.

## Options

+ `--threads <n>` — number of concurrent browser tabs. The default is 15.
+ `--timeout <seconds>` — timeout for each connection attempt. The default is 15.
+ `-d, --debug` — debug output.
+ `-v, --version` — show the version.
+ `screenshot ... -p, --ports <port ...>` — ports to try for IP targets.
+ `grab ... -x, --xpath <xpath>` — extract content with an XPath.
+ `grab ... -l, --links` — extract all links.
+ `wmdb <scan-folder>/` — open a scan result database.
+ `wmapi [host] [port]` — start the API on this address. The default is `127.0.0.1:8000`.
+ `wmdb` commands: `servers`, `hosts`, `generate_report`.

## Notes

+ Kali: `sudo apt install witnessme`.
+ Arch: use the AUR, or `pipx install witnessme` (the upstream README shows `pipx`).
+ WitnessMe needs a Chrome or Chromium browser for Pyppeteer. The first run may download a browser. Without a browser, the screenshot mode fails.
+ The splash screen and the screenshot options of the Kali package can differ from the README. Run `--help` to see the exact flags on your system.
+ A headless browser visits each page. Pages with scripts can call back to other hosts. Limit the target list to the scope.
+ Screenshots can contain session data, internal hostnames, and client content. Store and share the scan folder as sensitive data.
+ The database is SQLite. You can query it with `sqlite3`, or use `wmdb`.
+ For the older screenshot tool, see `eyewitness.md` in this folder.
