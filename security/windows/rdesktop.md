# Introduction
+ rdesktop is the classic lightweight RDP client for Linux — rock solid, tiny, and script-friendly.
+ Fast choice for chaining remote desktop sessions from routers, boxes, or stripped-down pentest environments.
+ FreeRDP is more featureful; rdesktop still wins on simplicity, with disk and printer redirection built in.

# Commands
1. **Basic connect with username and prompt for password:**
```bash
$ rdesktop 192.168.1.10
$ rdesktop -u user 192.168.1.10
```

2. **Full credentials on the command line:**
```bash
$ rdesktop -u user -p 'Passw0rd!' -d corp 192.168.1.10
```
+ `-d` adds the domain, useful for domain accounts.

3. **Set the window size and run fullscreen:**
```bash
$ rdesktop -g 1280x800 192.168.1.10
$ rdesktop -f 192.168.1.10
```
+ Ctrl+Alt+Enter toggles fullscreen back to windowed.

4. **Share a local disk / directory with the remote session:**
```bash
$ rdesktop -u user -p 'Passw0rd!' -r disk:local=/opt/share 192.168.1.10
```
+ inside the remote box the share shows as `\\tsclient\local`.

5. **RDP on a nonstandard port and with a sound / clipboard redirect:**
```bash
$ rdesktop -u admin -p 'Passw0rd!' 192.168.1.10:3390
$ rdesktop -u admin -p 'Passw0rd!' -r sound:local 192.168.1.10
```

6. **Save the session output to a file for scripting (kiosk / headless connections):**
```bash
$ rdesktop -u user -p 'Passw0rd!' -r sound:off -r clipboard:off -m 192.168.1.10
```

## Options
+ *-u / -p*    : username / password.
+ *-d*         : domain for domain accounts.
+ *-g WxH*     : desktop resolution (e.g. `-g 1024x768` or `-g 80%` percent of screen).
+ *-f*         : fullscreen mode.
+ *-r disk:NAME=/path*  : map a local directory to the remote session as a disk drive.
+ *-r sound:*  : audio redirection (`local`, `remote`, `off`).
+ *-r clipboard:off*    : disable clipboard sharing.
+ *user@IP:PORT*        : append `:port` to the target for a custom RDP port.

## Notes
+ On Kali: `apt install rdesktop`; on Arch `sudo pacman -S rdesktop` is available in the repos.
+ FreeRDP has more protocol features (NLA/ Kerberos, /pth, /dynamic-resolution) — pick it for those; rdesktop for simplicity.
+ Older Windows NT/2000 targets may still need `4.0` / `5.0` mode (`-0` low-noise or `-N`).
+ Clipboard and disk redirection are gold for CTF / pentest workflows (drop a payload, pull back a loot file).
+ For hash-based auth, stick with xfreerdp3 `/pth:` (rdesktop does not support it).
