# Introduction

+ Cisco Auditing Tool (CAT) is a small Perl script that scans Cisco routers for common vulnerabilities.
+ It tries common passwords on Telnet, checks SNMP community strings, and reports known weak points.
+ The script name is `CAT`. It is not the GNU `cat` file command.
+ CAT is an old tool from the early 2000s. It is useful in a lab with old router images.
+ Use it only on routers that you own, or that you have written permission to test.

# How it works

```
 CAT  --- Telnet / SNMP requests --->  Cisco router
   |
   +--> tries names/passwords from a dictionary
   +--> checks SNMP community strings
   +--> prints found issues
```

+ CAT is a single Perl file. It uses the host, port, and wordlists that you give it.
+ It talks to the router in clear text. On a production network, the login attempts and SNMP reads are visible to the administrator.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install cisco-auditing-tool
```

2. **Scan a router on Telnet port 23 with a password list:**
```bash
$ CAT -h 192.168.99.230 -p 23 -a /usr/share/wordlists/nmap.lst
```
+ `-h` is the target host. `-p` is the target port. `-a` is the password dictionary file.
+ The output shows each guessed password as `Invalid Password` or as a found password.

3. **Show the script help:**
```bash
$ CAT --help
```
+ CAT uses Perl `Getopt::Std`. It accepts `-h`, `-f`, `-p`, `-w`, `-a`, `-l` with arguments, and `-i`, `-q` as boolean flags.
+ Read the first lines of the script for the exact meaning of the flags in this version:
```bash
$ head -40 /usr/bin/CAT
```

4. **Save the output to a file:**
```bash
$ CAT -h 192.168.99.230 -p 23 -a /usr/share/wordlists/nmap.lst > cat-scan.txt 2>&1
```

## Options

+ `-h <host>` — target router host or IP address.
+ `-p <port>` — target TCP port. Telnet is port 23.
+ `-a <file>` — password dictionary file.
+ `-f <file>`, `-w <file>`, `-l <file>` — extra file options of the script. Check the script header for this version.
+ `-i` — interactive mode.
+ `-q` — quiet mode.

## Notes

+ Kali: `sudo apt install cisco-auditing-tool`.
+ Arch: CAT is not in the official repositories. Get the script from the Kali source repository or the upstream project.
+ The package installs `/usr/bin/CAT`. The binary name is in upper case. Do not confuse it with `/bin/cat`.
+ Modern Cisco IOS uses SSH and strong SNMPv3 settings. CAT does not cover SNMPv3 or SSH. For modern devices, also check the SSH configuration, SNMPv3, and the device logs.
+ The tool tries many passwords. On a real device, this can lock accounts or fill the log. Test on a lab device first.
+ For Cisco finding notes, see `cisco-ocs.md`, `cisco-torch.md`, and `copy-router-config.md` in this folder.
