# Introduction

+ Samba is the Linux/Unix implementation of the SMB/CIFS protocol. It lets Linux hosts share files and printers with Windows, macOS, and other Linux hosts.
+ The suite has two main daemons:
  - `smbd` — the file and printer server for SMB clients.
  - `nmbd` — the NetBIOS name server and browse master.
+ It also includes `samba-tool`, `net`, `pdbedit`, `smbpasswd`, `sharesec`, `smbstatus`, and `testparm`.
+ Samba can run as a member server in an Active Directory domain, or as an AD domain controller (Samba AD DC).
+ In a security test, Samba is a common target: anonymous shares, weak share permissions, SMB signing that is off, and old SMB protocol versions.
+ Samba is a service, not a scanner. The client tools are in `smbclient.md`, and the AD enumeration tools are in `enum4linux.md` and `netexec.md`.
+ Configure Samba only on systems that you own, or that you have written permission to change.

# How it works

```
 Windows / Linux SMB client
        |  SMB (TCP 445), NetBIOS (TCP 139, UDP 137/138)
        v
   +---------+       +---------+       +-------------------+
   |  nmbd   |       |  smbd   | ----> | shared folders    |
   | name    |       | file +  |       | printers          |
   | service |       | print   |       | user/group auth   |
   +---------+       +---------+       +-------------------+
        |                 |
        +-------- /etc/samba/smb.conf --------+
```

+ `smb.conf` holds the global settings and the share sections. Each shared folder is a `[share-name]` block.
+ Samba checks the user with its own password database (`smbpasswd`, `pdbedit`) or with an external source (AD, LDAP, or `winbind`).
+ SMB signing and SMB encryption are protocol features. Without signing, an attacker on the network can modify SMB traffic. Without encryption, the traffic is readable.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install samba samba-common-bin
```
+ The full Samba suite is large. Install only the packages that you need. The client tools are in `smbclient`, which is a separate package.

2. **Check the version and the configuration:**
```bash
$ smbd -V
$ testparm
```

3. **Edit the main configuration:**
```bash
$ sudo nano /etc/samba/smb.conf
```
+ Example share block:
```ini
[labshare]
    path = /srv/labshare
    read only = yes
    browseable = yes
    valid users = @smbusers
```
+ After a change, run `testparm -s` to check the syntax.

4. **Create the folder and the Samba user:**
```bash
$ sudo mkdir -p /srv/labshare
$ sudo useradd -M -s /usr/sbin/nologin labuser
$ sudo smbpasswd -a labuser
$ sudo smbpasswd -e labuser
```
+ `smbpasswd -a` adds the user and asks for a password. `-e` enables the account.

5. **List and manage Samba users:**
```bash
$ sudo pdbedit -L
$ sudo pdbedit -L -v labuser
$ sudo pdbedit -x labuser
```

6. **Start and check the service:**
```bash
$ sudo systemctl enable --now smbd nmbd
$ sudo systemctl status smbd
```

7. **Show the current sessions and open files:**
```bash
$ sudo smbstatus
$ sudo smbstatus -S
```

8. **List shares from the server itself:**
```bash
$ smbclient -L //127.0.0.1 -N
$ smbclient //127.0.0.1/labshare -U labuser
```
+ `-N` uses no password (anonymous or guest). Inside `smbclient`, type `ls`, `get`, and `put`.

9. **Check and change share permissions:**
```bash
$ sudo sharesec labshare -v
$ sudo sharesec labshare -a 'ALLOWED:labuser:0x001F01FF'
```
+ The share ACL is separate from the file system permissions. Both must permit access.

10. **Set the minimum and maximum SMB protocol and signing:**
```ini
[global]
    server min protocol = SMB2_10
    server signing = mandatory
    smb encrypt = required
```
+ Put these in the `[global]` section. `reporting` tools may need SMB1 for old clients; SMB1 is insecure. Leave it off unless an old device needs it.

11. **Use `net` for basic checks:**
```bash
$ net version
$ net status shares
$ net user
```

12. **Samba AD DC basics (lab only):**
```bash
$ sudo samba-tool domain provision --realm=LAB.LOCAL --domain=LAB --adminpass='PASSW0RD!'
$ sudo samba-tool domain info 127.0.0.1
$ sudo samba-tool user list
```
+ `samba-tool domain provision` installs a new domain. Run it only in a lab or on a new host.

13. **Connect a Samba member server to an existing AD domain:**
```bash
$ sudo net ads join -U Administrator
$ sudo net ads testjoin
$ sudo net ads info
```

14. **Reset the Samba password cache after a change:**
```bash
$ sudo smbcontrol all reload-config
```

## Options and files

+ `/etc/samba/smb.conf` — main configuration.
+ `smbd` — SMB file and print server. TCP 445.
+ `nmbd` — NetBIOS name server. UDP 137/138 and TCP 139.
+ `testparm` — check the configuration file. `-s` prints the non-default settings.
+ `smbpasswd` — manage Samba user passwords. `-a` add, `-e` enable, `-d` disable.
+ `pdbedit -L` — list Samba users. `-x` remove a user.
+ `sharesec` — view and change share ACLs.
+ `smbstatus` — list sessions, locks, and open files.
+ `net ads join -U <user>` — join a domain. `net ads testjoin` checks the join.
+ `samba-tool` — AD DC management. `domain provision`, `domain info`, `user list`.
+ `wbinfo`, `ntlm_auth` — winbind tools for domain users and authentication.

## Notes

+ Kali: `sudo apt install samba`. Arch: install `samba` from the official repositories.
+ Open shares are a common finding. Check `smb.conf` for shares with `guest ok = yes` and a writable path.
+ Check `server signing` and `smb encrypt`. SMB signing stops SMB relay attacks. SMB encryption stops traffic reading. Current Samba defaults are stronger than old Samba 3 configs.
+ SMB1 (`ntlm auth`, `server min protocol = NT1`) is insecure. Do not enable it on a new server. Use SMB2 or SMB3.
+ `map to guest = bad user` lets a wrong user name fall back to the guest account. Set it only if anonymous access is intended.
+ Samba often runs on a host with other services. Look at the file system permissions behind each share as well as the share ACL.
+ For the client side, see `smbclient.md` in this folder. For enumeration, see `enum4linux.md` and `netexec.md`.
