# Introduction
+ theHarvester gathers public information on a domain or company name.
+ It collects hostnames, email addresses, IP addresses, URLs, ASNs, people, and breach names from search engines, certificate logs, DNS datasets, and other public sources.
+ Run it only against a target you own or have permission to test.

# Start
## Installation
+ From BlackArch
```bash
$ sudo pacman -S theharvester
```

+ From the current source. Needs [uv](https://docs.astral.sh/uv/) and Python 3.14.
```bash
$ git clone https://github.com/laramies/theHarvester.git
$ cd theHarvester
$ uv sync
$ uv run theHarvester -h
```

> [!NOTE]
> Commands below use `theHarvester`. From a source checkout, prefix them with `uv run`. A distro package can lag upstream, so check `theHarvester -h` if a flag is missing.

## Basic Syntax
```bash
$ theHarvester -d <domain> -b <sources>
```

`-d` is required. `-b` is a comma-separated list of source names, or one of these selectors: `subdomains`, `emails`, `ips`, `asns`, `urls`, `people`, `breaches`, `all`.

+ `all` runs every passive (P0) source. It does not resolve names, brute-force DNS, or contact the target.
+ A selector such as `subdomains` runs every source that can return that type. It does not drop other result types those sources also return.
+ Sources that need a key read `~/.theHarvester/api-keys.yaml`. The file is created on first use. Do not commit it.

# Options
## Search
+ **-d, --domain** : Domain or company name to search.
+ **-b, --source** : Sources or a capability selector.
+ **-l, --limit** : Max results per source. Default is 500. `0` removes the local cap.
+ **-S, --start** : Result offset for sources that paginate. Default is 0.
+ **-j, --source-workers** : How many sources run at once. Default is 3.
+ **-f, --filename NAME** : Write `NAME.jsonl`, `NAME.json`, and `NAME.xml`.
+ **--no-hosts** : Keep emails, IPs, URLs, and the rest. Drop hostname results.
+ **-q, --quiet** : Skip missing API key warnings.
+ **-v, --verbose** : Print diagnostic messages.
+ **-p, --proxies** : Send supported HTTP requests through `~/.theHarvester/proxies.yaml`. The run stops if no proxy is set.

## Active checks
These contact DNS or the target. They stay off unless you pass the flag.

+ **-r, --dns-resolve** : Resolve discovered hostnames. Optional: comma-separated resolver IPs, or a file with one IP per line.
+ **-c, --dns-brute** : DNS brute force the domain.
+ **-n, --dns-lookup** : PTR lookup on the /24 of each discovered IPv4 address.
+ **-t, --take-over** : Look for takeover indicators. An indicator is not proof of a takeover.
+ **-s, --shodan** : Query the Shodan Host API for discovered IPs. Needs a Shodan key.
+ **-a, --api-scan** : Request common API paths on discovered hosts.
+ **--screenshot DIR** : Save screenshots of reachable hosts into `DIR`.
+ **--vhost** : Test harvested hostnames against harvested IPs over HTTP and HTTPS.

# Examples
1. **Help**
```bash
$ theHarvester -h
```

2. **Passive search with two sources that need no API key**
```bash
$ theHarvester -d example.com -b crtsh,certspotter
```

3. **Add another passive source**
```bash
$ theHarvester -d example.com -b crtsh,certspotter,commoncrawl
```

4. **Every passive source**
```bash
$ theHarvester -d example.com -b all
```

5. **Sources that can return subdomains**
```bash
$ theHarvester -d example.com -b subdomains
```

6. **Emails and URLs, plus one named source**
```bash
$ theHarvester -d example.com -b emails,urls,certspotter
```

7. **Save the report**
```bash
$ theHarvester -d example.com -b crtsh,certspotter -f report
```

+ Writes `report.jsonl`, `report.json`, and `report.xml`. Completed runs are also stored in `~/.local/share/theHarvester/stash.sqlite`.

8. **Hostnames only, no local result cap**
```bash
$ theHarvester -d example.com -b subdomains -l 0 -f hosts
```

9. **Resolve names found by a passive search**
```bash
$ theHarvester -d example.com -b crtsh,certspotter -r
```

10. **Pull hostnames out of a saved JSONL report**
```bash
$ jq -r 'select(.type == "hostname") | .value' report.jsonl
```

> [!NOTE]
> Sources that work with no key include `crtsh`, `certspotter`, `commoncrawl`, `duckduckgo`, `otx`, `rapiddns`, `urlscan`, and `hackertarget`. `hunter`, `censys`, `virustotal`, `securityTrails`, `shodan`, and `github-code` need a key in `api-keys.yaml`.
>
> Github: [theHarvester](https://github.com/laramies/theHarvester)
