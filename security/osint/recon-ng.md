# Introduction
+ Recon-ng is a full-featured, web-based reconnaissance (OSINT) framework with a Metasploit-like interface.
+ It has independent modules from DNS enumeration, contact scraping to social media and timezone/screenshot lookups — a framework for gathering info about targets, not an exploit tool.
+ Its marketplace model (`marketplace`) lets you install individual modules with a market command (`marketplace install ...`), and uses a SQL database per workspace for results.

## Basic Syntax
```bash
$ recon-ng [options] [workspace-name]
```

## Commands
1. **Help command inside recon-ng:**
```bash
$ recon-ng
[recon-ng][default] > help
```

2. **Create and switch to a new workspace:**
```bash
[recon-ng][default] > workspaces create pentest-target
[recon-ng][target] > workspace list
```

3. **Browse and install modules from the marketplace:**
```bash
[recon-ng][target] > marketplace search
[recon-ng][target] > marketplace install recon/domains-hosts/hackertarget
```

4. **Load a module and view its options:**
```bash
[recon-ng][target] > modules load recon/domains-hosts/hackertarget
[recon-ng][target][hackertarget] > info
```

5. **Set the target domain and run the module:**
```bash
[recon-ng][target][hackertarget] > options set SOURCE example.com
[recon-ng][target][hackertarget] > run
```

6. **Show the collected results (hosts table):**
```bash
[recon-ng][target] > show hosts
```

7. **Search / dump the database:**
```bash
[recon-ng][target] > db query SELECT * FROM hosts
```

8. **Turn results of one module into input for another (pivoting):**
```bash
[recon-ng][target] > marketplace install recon/hosts-hosts/resolve
[recon-ng][target] > modules load recon/hosts-hosts/resolve
[recon-ng][target][resolve] > run
```

## Modules
| Module | Purpose |
| ------ | ------- |
| recon/domains-hosts/* | subdomain and host enumeration |
| recon/contacts/* | email/username harvesting |
| recon/netblocks-hosts/* | netblock/IP to hosts |
| recon/profiles-contacts/* | social media contacts |
| reporting/* | generate HTML / CSV / xlsx reports |

## Notes
+ Many modules need free API keys — add them to the keys table via `keys add <service> <key>`.
+ Google dorking and keyword-matching modules are useful for finding exposed metadata.
+ On Arch install `yay -S recon-ng` from AUR; on Kali it is preinstalled (`apt install recon-ng`).
