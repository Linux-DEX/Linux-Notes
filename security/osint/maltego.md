# Introduction

+ Maltego is the classic commercial OSINT visualization tool — a link-analysis GUI where you place entities (domain, person, e-mail, IP...) and run transforms that expand them into related data
+ Transforms are plug-ins that call data sources (WHOIS, DNS, breach DBs, social networks, Shodan...) and map their results onto the graph automatically
+ Powerful for building relationship pictures during recon: infra, staff, domains and aliases in one canvas

# Commands

1. **Launch Maltego from a desktop session:**
```bash
$ maltego
```
+ GUI only, there is no real CLI workflow — this is a right-click tool

2. **First-run setup (inside the GUI):**
+ Sign in with a Maltego account (Community edition is free, one work-space, limited runs)
+ Later, pick a Machine (e.g. "Footprint L1") to auto-enumerate a domain

# Notes

+ Kali: `apt install maltego`
+ Arch: `yay -S maltego` (AUR); unofficial packages may lag behind upstream
+ The free Community edition throttles runs/day — upgrade or imbalance with local transforms for serious work
+ Learn the graph workflow: seed Entity → right-click → run Transform → drill into the result
+ Community or paid transform hubs need API keys (Shodan, WHOISxml, etc.) configured per transform
+ Entities have a URL-based "discovery" of their own — hover tips explain what a transform sends where, worth reading before running anything
+ Save graphs as .mtz files so recon graphs can be shared with teammates or reopened later
