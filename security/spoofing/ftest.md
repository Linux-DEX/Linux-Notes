# Introduction
+ ftester (ftest/ftestd) is a firewall and IDS testing tool that does "packet emulation".
+ It reads a rule-file (ftest.conf), sends crafted packets one by one, and compares what gets through.
+ `ftest` is the sender, `ftestd` is the receiver at the far side; together they reveal filtering behavior.
+ Designed to test spoofed-source filtering, TTL filtering, IDS evasion, and egress/ingress rules.

# Commands
1. **Run the sender using a test definition file:**
```bash
$ ftest -f ftest.conf
```
+ Each line in ftest.conf is a packet definition (source IP, TTL, flags, payload, target, port) referencing a spoof class.

2. **Spoof source addresses from a real victim host so IDS sees the victim as origin:**
```bash
$ ftest -f ftest.conf -s 10.10.10.5
```
+ `-s` spoofs the source IP; ftestd on the receiver logs what actually arrived.

3. **Run the receiving collector on the far side of the firewall:**
```bash
$ ftestd -v -p 40000 10.10.10.5
```
+ ftestd listens, records forged landmarks, and writes ftest.log with what made it through.

4. **Compare what was sent vs. received:**
```bash
$ ftest -f ftest.conf -d ftest.log <target_IP>
```
+ `-d` diffs the sender log against ftestd's to show exactly which rules pass and which are blocked.

5. **Tune timing/packet pacing when testing rate-limited firewalls:**
```bash
$ ftest -f ftest.conf -l -m 100
```
+ `-l` loads comma-separated hex patterns in the packet definitions; `-m` sets max denied-slot time.

## Options
+ `-f FILE` — the test configuration (packet definitions, one per line).
+ `-s IP` — spoof the source address.
+ `-d FILE` — diff mode comparing ftest.log (received) against your sends.
+ `-v` — verbose; `-p PORT` — port ftestd listens on.
+ `-r` — replay packets from a previously captured ftest log.

## Notes
+ Install on Kali: `apt search ftester` — package availability fluctuates across Kali releases; check first.
+ Arch: rarely packaged — clone from the source repo or `yay -S ftester` if available in AUR.
+ ftest.conf syntax is described inside the sample configs that ship with the tool — read them before editing.
+ Works best in a controlled lab: spoofing source IPs across a real Internet path will get dropped by ISP ingress filters.
+ Combine with a packet capture (`tcpdump -w`) to see exactly which of your test packets hit the target.
