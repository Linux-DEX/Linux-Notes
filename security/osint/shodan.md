# Introduction

+ Shodan is a search engine for internet-connected devices and services. It is not a web page index.
+ Shodan scans the IPv4 and IPv6 address space and stores the reply of each service. The reply is a banner.
+ A banner contains the port, the protocol, the software name and version, the TLS certificate, and often the HTML title.
+ You search the banner database with filters, for example `product:nginx`, `port:3389`, or `org:"Example Ltd"`.
+ Security teams use Shodan to find assets that they did not know were public. Attackers use it for the same reason.
+ Use Shodan only on assets that you own, or that are in your authorized scope. Do not use it to access a system without permission.

# How it works

```
   Internet hosts
   (banners: port, service, TLS, HTML)
          |
          v
   Shodan crawler  --->  Shodan database  <---  filters: port:, org:, product:
                               ^
                               |
                     +---------+----------+
                     | web UI / CLI / API |
                     +---------+----------+
                               |
                               v
             host list, counts, facets, JSON export
```

+ The crawler collects the banners. The database stores them. A query reads the database. Shodan does not scan on demand unless you send a scan request.
+ A search result is a point in time. The data can be months old. Use `shodan host <ip>` to see the time of the last scan.

# Commands

1. **Install the CLI:**
```bash
$ pipx install shodan
```
+ `pipx` keeps the CLI in its own environment. Use `python -m pip install --user shodan` if you do not have `pipx`.

2. **Save your API key:**
```bash
$ shodan init YOUR_API_KEY
```
+ Get the key from `account.shodan.io`. The CLI stores it in `~/.shodan/api_key`.

3. **Show the account and the credits:**
```bash
$ shodan info
$ shodan myip
```

4. **Search with filters:**
```bash
$ shodan search 'product:nginx country:DE'
$ shodan search 'port:3389 org:"Example Ltd"'
$ shodan search 'http.title:"Dashboard" has_vuln:true'
```

5. **Count the results without a download:**
```bash
$ shodan count 'product:mongodb'
```
+ `count` does not use query credits.

6. **Summarise the results with facets:**
```bash
$ shodan stats --facets country,org 'product:mongodb'
```

7. **Look at one host:**
```bash
$ shodan host 203.0.113.10
```
+ A host lookup does not use query credits.

8. **Show the DNS records and the subdomains of a domain:**
```bash
$ shodan domain example.com
```

9. **Download a result set and read it offline:**
```bash
$ shodan download jenkins.json.gz 'product:jenkins'
$ shodan parse --fields ip_str,port,org,hostnames jenkins.json.gz
```

10. **Ask Shodan to scan an address:**
```bash
$ shodan scan submit 203.0.113.10
```

## Filters

| Filter | Example | What it matches |
| ------ | ------- | --------------- |
| `port:` | `port:22` | services on that port |
| `net:` | `net:198.51.100.0/24` | an address range |
| `org:` | `org:"Example Ltd"` | the organisation that owns the address |
| `asn:` | `asn:AS15169` | an autonomous system |
| `country:` | `country:DE` | a two-letter country code |
| `product:` | `product:nginx` | the software that Shodan found |
| `version:` | `version:2.4.49` | the software version |
| `os:` | `os:"Windows Server 2012"` | the guessed operating system |
| `hostname:` | `hostname:example.com` | the hostname of the address |
| `http.title:` | `http.title:"index of /"` | the HTML title |
| `has_vuln:` | `has_vuln:true` | hosts with a known vulnerability |
| `ssl.cert.subject.cn:` | `ssl.cert.subject.cn:example.com` | the certificate subject |

## Credits

+ 1 query credit gives 100 results.
+ A search uses 1 query credit when it contains a filter, or when you get a page after the first page.
+ A host lookup and a count do not use query credits.
+ 1 scan credit gives a scan of 1 IP address.
+ The credits reset at the start of each month.

## Notes

+ Shodan shows data that is already public. A result can be out of date. Confirm each result with your own scan (`nmap`) before you report it.
+ Use `net:` to limit a search to the address ranges of your client. This keeps the query in scope and limits the credits.
+ A `has_vuln:true` result shows a banner that matches a CVE signature. It does not prove that the target is exploitable.
+ With a free account, most filtered searches fail. Normal work needs a paid membership or an API plan.
+ Some endpoints need a paid API plan. If the CLI shows `Access denied (403)`, your plan does not include that endpoint.
+ Kali: `apt install shodan` if your image includes the package. Otherwise use `pipx install shodan`. Arch: `yay -S python-shodan`, or `pipx install shodan`.
