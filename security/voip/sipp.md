# Introduction

+ SIPp is a SIP traffic generator and load/stress testing tool for VoIP systems.
+ Ships as a single binary supporting user (UAC) and server (UAS) modes with custom XML scenarios.
+ Commonly used to benchmark PBX capacity, test proxies, and stress-test media gateways.
+ Compiled with TLS, SIP over TCP, media and playback support in the full build.

# Commands

1. **Run a basic UAS (server) scenario on the default port:**
```bash
$ sipp -sn uas
```
+ Listens on 5060 waiting for incoming INVITEs.

2. **Load test a target PBX with a custom scenario:**
```bash
$ sipp 192.168.1.10:5060 -sf scenario.xml
```

3. **Run as a UAC with the embedded uac scenario:**
```bash
$ sipp -sn uac 192.168.1.10 -d 5000
```

4. **Limit concurrency and call rate:**
```bash
$ sipp -sn uac 192.168.1.10 -l 100 -r 10
```
+ `-l 100` max simultaneous calls, `-r 10` calls per second.

5. **Use a CSV file with variable user data:**
```bash
$ sipp -sf uac.xml 192.168.1.10 -inf users.csv
```

## Options

+ `-sf file.xml` — use a custom scenario file.
+ `-sn name` — embedded scenario (uas, uac, regexp_check, etc.).
+ `-r rate` — call rate per second (default 10).
+ `-l limit` — max concurrent calls.
+ `-d duration` — hold calls open for X ms.
+ `-mp value` — RTP echo media port.
+ `-trace_msg` — log SIP messages to file for debugging.

## Notes

+ Scenario files are XML; SIPp accepts regexes, variables, branching, and CPS ramp control.
+ Press keys in the TUI: `q` quit, `s` stats dump, `1`/`2`/`3` change display screens.
+ On Kali: `apt install sip-tester` (binary named sipptest/sipp) or `apt install sipp` depending on release.
+ On Arch: `pacman -S sipp`.
+ Always lower the rate first on production PBXes — SIPp easily floods a softswitch.
