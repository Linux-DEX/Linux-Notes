# Introduction

+ PROTOS SIP test suite is a academic/industry set of test-cases for checking SIP stack robustness.
+ Sends malformed SIP messages to see if a PBX/softphone crashes or leaks resources — classic fuzzing discipline from the University of Oulu.
+ Java-based; driven either via the `sipj.jar` CLI or a small wrapper script.
+ Short-note tool: not interactive, but great for regression / crash testing an Asterisk/VoIP product.

# Commands

1. **Run a full c07-sip test case batch against a host:**
```bash
$ java -jar sip.jar c07-sip-r2 192.168.1.10 -c 560 5060
```

2. **Run via the wrapper script (if installed on Kali):**
```bash
$ protos-sip -target 192.168.1.10 -file c07-sip-r2
```
+ Exact wrapper syntax varies; check `/usr/share/protos-sip` for README.

3. **Point the test at a specific port:**
```bash
$ java -jar sip.jar c07-sip 192.168.1.10 -c 560 5060
```

## Options

+ `<batch>` — test-case set (e.g., c07-sip-r2).
+ `<target>` — host under test.
+ `-c N` — number of test cases to execute.
+ Last numeric arg — SIP port (5060 default).

## Notes

+ Run on an isolated lab network — some cases crash the SIP service mid-suite.
+ Watch the target (logs, uptime, packet counters) while the suite runs to spot crashes.
+ On Kali: `apt install protos-sip`.
+ On Arch: `yay -S protos-sip` (AUR) or download the suite from the PROTOS project page.
+ Requires a JVM (`pacman -S jre-openjdk` on Arch as a dependency).
+ Success = no crash; a hang or 503 storm indicates a fragile SIP stack.
