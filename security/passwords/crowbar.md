# Introduction
+ Crowbar is a network login brute-forcer focused on a handful of services with non-standard auth.
+ It supports SSH private keys, SVN, RDP (via FreeRDP), VNC and OpenVPN.
+ Its killer feature is SSH key brute force - trying many `.pem`/private keys against SSH.

# Commands
1. **Brute force SSH with private keys:**
```bash
$ crowbar -b sshkey -s 192.168.1.10/32 -U root -k keys.txt
```
+ `-b` is the service type, `-k` the key list, `-U` a single user (or `-U` a user file).

2. **Attack RDP on a subnet:**
```bash
$ crowbar -b rdp -s 192.168.1.0/24 -U users.txt -P pass.txt
```

3. **Attack VNC with a password list:**
```bash
$ crowbar -b vnckey -s 192.168.1.10/32 -P pass.txt
```
+ VNC auth uses the `vnckey` module in crowbar.

4. **Force OpenVPN to use a given key and config:**
```bash
$ crowbar -b openvpn -s <server> -P pass.txt -p ovpn-config.ovpn -k client.key
```

5. **Save a log of what was attempted and what hit:**
```bash
$ crowbar -b sshkey -s 192.168.1.10/32 -U root -k keys.txt -S
```
+ `-S` keeps a per-attempt log file.

6. **Attack SVN over a subnet:**
```bash
$ crowbar -b svn -s 192.168.1.0/24 -U users.txt -P pass.txt
```

## Options
+ *-b <service>* : Brute force type: sshkey, rdp, vnckey, svn, openvpn.
+ *-s <cidr>*    : Target subnet, `/32` for a single host.
+ *-U <user|file>* : Username or a user file.
+ *-P <pass|file>* : Password or a password file.
+ *-k <keyfile>* : Private key file to try (single file or a list).
+ *-p <file>*    : OpenVPN config file when attacking OpenVPN.
+ *-S*           : Save/leave a log file of activity.

## Notes
+ On Kali: `apt install crowbar` (Kali repo).
+ On Arch: `yay -S crowbar` (install via AUR).
+ The sshkey module is an easy way to test many leaked keys against one SSH server.
+ Narrow subnets keep the run fast and the logs clean.
+ Successes are printed on the console; use `-S` if a tidy log file matters.
