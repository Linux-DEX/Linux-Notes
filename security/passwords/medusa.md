# Introduction
+ Medusa is a fast, modular, parallel login brute-forcer supporting many protocols.
+ Modules exist for SSH, FTP, HTTP, SMB, Telnet, MySQL, PostgreSQL, RDP and more.
+ Handles multiple hosts, users, and password lists simultaneously with thread tuning.

# Commands
1. **Brute force SSH across a list of hosts:**
```bash
$ medusa -H hosts.txt -U users.txt -P pass.txt -M ssh
```
+ `-H`/`-U`/`-P` each take host/user/password lists; `-M` picks the protocol module.

2. **Single target, single user, list of passwords:**
```bash
$ medusa -h 192.168.1.10 -u root -P pass.txt -M ssh
```

3. **Stop on the first valid hit per host:**
```bash
$ medusa -h 192.168.1.10 -U users.txt -P pass.txt -M ftp -f
```
+ `-f` stops a host after one success (-F stops the whole run).

4. **Try the null password and the username as password:**
```bash
$ medusa -h 192.168.1.10 -u admin -P pass.txt -M ssh -e ns
```
+ `-e ns` means n = empty password, s = password same as username.

5. **Brute force SMB with a specific module:**
```bash
$ medusa -h 192.168.1.10 -U users.txt -P pass.txt -M smbnt
```

6. **List every available module:**
```bash
$ medusa -d
```

## Options
+ *-h <host>*    : Single target host.
+ *-H <file>*    : Host list file.
+ *-u/-U*        : Username argument or list file.
+ *-p/-P*        : Password argument or list file.
+ *-M <mod>*     : Module name (ssh, ftp, http, http-post-url-form, smbnt, telnet, mysql...).
+ *-t <n>*       : Total threads (parallel attempts); default around 10.
+ *-f/-F*        : Stop per-host (-f) or globally (-F) after a success.
+ *-e ns*        : Try null (n) and same-as-username (s) passwords.
+ *-d*           : Show available modules.

## Notes
+ On Kali: `apt install medusa`.
+ On Arch: `pacman -S medusa` (community) or `yay -S medusa` if not in repos.
+ Tune `-t`; too many threads gets accounts locked out or floods logs.
+ Some modules need specific syntax for advanced cases: `-M ssh -m AUTH:...`.
+ Prefer targeted wordlists (seclists, ceWL output) over huge dumps for speed.
