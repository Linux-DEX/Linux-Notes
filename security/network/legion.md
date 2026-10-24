# Introduction

- **Legion** is a semi-automatic network penetration testing GUI, an actively maintained fork of the older **Sparta** project.
- It orchestrates nmap/unicornscan, service detection, brute-forcing (hydra, medusa), and exploits from a single GUI.
- Great for multi-target engagements where you want point-and-click workflow instead of a wall of terminal tabs.
- Note: Legion's GUI is desktop-only; run it from a graphical Kali session (works over RDP/X11 forwarding, not plain SSH headless).

# Commands

1. **Launch Legion GUI (as root for full scanner power):**
```bash
$ sudo legion
```
+ Scheduling its scans from a terminal is possible — check the scripts panel inside the GUI.

2. **Add targets via nmap directly to feed Legion workspace:**
```bash
$ sudo nmap -sV -O 192.168.1.0/24 -oX scan.xml
```
+ Import `scan.xml` in the GUI via GUI → Hosts → Import nmap XML.

3. **Run in a virtual display when there's no desktop (headless trick):**
```bash
$ Xvfb :1 -screen 0 1280x1024x24 && DISPLAY=:1 sudo legion
```
+ Combine with a VNC viewer to see the GUI remotely.

4. **Restart cleanly if the pyramid/mongo backend got stuck:**
```bash
$ sudo pkill -f legion && rm -rf ~/.local/share/legion && sudo legion
```

## Options

+ GUI Right-click on hosts — quick actions: open port scan, brute-force, exploit modules.
+ **Hosts panel** — add single IPs, ranges, or nmap/XML imports.
+ **Dictionaries panel** — attach custom wordlists for brute-forcing tasks.
+ **CVE/Finding view** — click a service row to see detected CVEs and tool output.

## Notes

- Install (Kali): `apt install legion` — full GUI toolkit.
- Install (Arch): `yay -S legion-git` (AUR).
- Needs a desktop environment or `Xvfb` + VNC for a headless machine.
- Under the hood it spawns hydra, nmap, nikto; ensure those exist (`which nmap hydra nikto`).
- Slightly slower than manual nmap; prefer CLI tools for large subnet sweeps.
- Stored results live in a local mongo/pyramid store — delete old workspaces to free space.
