# Introduction

+ WMI Tools (wmic/wmis, from the OpenWMI client project) are classic Linux CLI clients to talk to remote Windows machines over WMI/DCOM.
+ `wmic` runs WQL queries against instances (like `select * from win32_operatingsystem`).
+ `wmis` is the exec companion: invokes a command on the remote host through the `Win32_Process` Create path.
+ Works from any Linux host; requires valid Windows credentials and unfiltered DCOM/WMI ports (135 + high DCOM ports).

# Commands

1. **Query the OS and user on a remote Windows host:**
```bash
$ wmic -U user%pass //192.168.1.10 "select * from win32_operatingsystem"
$ wmic -U user%pass //192.168.1.10 "select * from win32_service where startmode='auto'"
```

2. **List running processes:**
```bash
$ wmic -U user%pass //192.168.1.10 "select Name,ProcessId from win32_process"
```

3. **Execute a command remotely via wmis:**
```bash
$ wmis -U user%pass //192.168.1.10 "cmd.exe /c whoami > \\\\?\\C:\\out.txt"
```

4. **Pass the hash style:**
+ `wmis` supports NTLM hashes for modern usage; classic cmd expects password strings.

## Options

+ `-U <user>%<pass>`: credentials for the target.
+ `//<ip>`: target host after the double slash.
+ Quoted string: the WQL query (`wmic`) or command line (`wmis`).
+ `--delimiter`: change output separators for cleaner parsing.

## Notes

+ Install on Kali: `apt install wmi` (provides /usr/bin/wmic and /usr/bin/wmis).
+ Install on Arch: `yay -S wmi-client` or build from the OpenWMI (IMSDK-based) source.
+ Requires 445/135 open plus RPC/DCOM; blocked on hardened hosts - try impacket's `wmiexec.py` as the modern alternative.
+ When port forwarding or firewall blocks DCOM high ports, Kerberos/SSH tunneling can be used with careful setup.
+ Once creds fail to work at all, verify SMB signing or Kerberos not just WMI config.
