# Introduction

+ termineter is a framework-style tool for assessing smart meters over ANSI C12.19 / C12.21 protocols, using optical probes or modem comms.
+ Runs plugin/module based (much like Metasploit), talking to meters for reading/setting registers and authentication brute-forcing.
+ Project is effectively unmaintained (defunct) but the Python source still runs on modern Python with small patches; it's a niche hardware auditing tool.
+ Requires a physical connection (optical probe like a "RogueDetection Probe" or serial interface) — not a network/HTTP tool.

# Commands

1. **Point termineter at an interface (serial/optical probe):**
```bash
$ termineter -i /dev/ttyUSB0
```
+ Opens the interactive termineter console attached to that serial interface.

2. **List and use modules inside the console:**
```bash
termineter> show modules
termineter> use read_table
```

3. **Show options for a module and run it:**
```bash
termineter> set Table 21
termineter> run
```
+ Example: `read_table` reads ANSI C12.19 table 21 (meter identification data).

4. **Get help / version info:**
```bash
$ termineter -h
```

## Options

+ `-i iface` — the serial communication interface (device path) for the meter connection.
+ `show modules` — list available framework modules.
+ `set <option> <value>` / `run` — standard framework-style module invocation.
+ Typical modules include read_table, write_table, and authentication/ID-related helpers.

## Notes

+ Source (with install instructions): https://github.com/securestate/termineter — Kali historically packaged it as `apt install termineter`, but it may now need pip (`pip install termineter`) and Python 2→3 fixes; check availability on your Kali release.
+ Arch: no official package — `yay -S termineter` if an AUR build exists, else clone and run the Python source.
+ The project appears discontinued/unmaintained (last meaningful commits ~2012); don't rely on it for modern smart-meter research without validating protocol compatibility.
+ For smart-meter/power-infrastructure work today, also look at the Defcon/Blackhat "GRIDEYE" style tooling and current IEC 61850 / C12.19 libraries in Python.
+ Niche tool, but great historically to demonstrate that utility metering is network-like and register-readable once you have the optical interface.
