# Introduction
+ portspoof deceptive-defense daemon: makes **all 65,535 TCP ports appear open** by answering SYN-ACKs for every port on the host.
+ Back-end optionally adds emulated services that chat "plausible" banners — the real open port(s) hide in a wall of 65k fakes.
+ Result for the attacker: nmap of the box is a flood of false positives; finding your actual services means guessing which of 65,535 is genuine.
+ Pure deception, not protection: it works with (not against) your real firewall and IDS (combine with Snort/Suricata alerts for the trap line).

# Commands
1. **Start portspoof (Kali helper script — sets the redirection rules):**
```bash
$ sudo portspoof-start
```
+ Enables it (typically by NAT-redirecting to the portspoof daemon, or ARP-style interception).

2. **Stop it and restore normal behavior:**
```bash
$ sudo portspoof-stop
```

3. **Run manually with banner emulation enabled:**
```bash
$ sudo portspoof -c /etc/portspoof/portspoof.conf -s /etc/portspoof/portspoof_signatures
```
+ `-s` supplies the signature file with 100+ fake service banners that respond to probes.

4. **Point it at a single port explicitly (no iptables help):**
```bash
$ sudo portspoof -p 1234 -c /etc/portspoof/portspoof.conf
```
+ Your firewall then redirects incoming ports to 1234 (the canonical setup described in the docs).

5. **Verify the deception from an external box:**
```bash
$ nmap -sV -T4 <spoofed-host>
```
+ Every port reports open, with random banner mixtures — the "cyberpunk confusion" effect.

6. **Test a regex-driven customized signature set:**
```bash
$ sudo portspoof -p 1234 -s ./my_signatures -c ./my_conf
```
+ Signature file supports regex-based responses — you can spit out fake exploit-vulnerable-looking banners to bait attackers into scanning your honey net.

## Options
+ `-p PORT` — listening port portspoof binds (default 12345+); your redirector forwards to it.
+ `-c FILE` — config file (port list / behavior).
+ `-s FILE` — services signatures (fake banners); bundled default has thousands of regex responses.
+ `-f FILE` — read ports from a file (per-port config) instead of "everything".
+ `-n` / `-d` — daemonize or verbose debug.

## Notes
+ Install on Kali: `apt install portspoof` (helper scripts live in /usr/bin).
+ Arch: `yay -S portspoof` from AUR — run with systemd service documented by its author.
+ Legit protection: only hides real services from naively-timed scans — for actual hardening keep a firewall, fail2ban, and a Snort/Suricata sensor side by side.
+ Note the performance price: every SYN gets a reply; on a busy box, combine `htop` monitoring to throttle with iptables rate limit.
+ Cross-refs in this repo: see linux/firewall for the iptables redirect rules and security/auditing/fail2ban for the defensive layer, and security/spoofing for the red-team mirror of this idea.
