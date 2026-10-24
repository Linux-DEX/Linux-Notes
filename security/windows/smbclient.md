# Introduction
+ smbclient is the Samba SMB/CIFS client — a ftp-like shell for interacting with Windows / Samba shares from Linux.
+ Lists remote shares, uploads / downloads files, reads the network browse list, and runs admin RPCs when the account is privileged.
+ Nearly every pentest lab starts the SMB portion with `smbclient -L` before touching anything heavier.

# Commands
1. **List the shares a host exports (-U with -N for anonymous):**
```bash
$ smbclient -L //192.168.1.10 -U user
$ smbclient -L //192.168.1.10 -N
```
+ `-U '%'` also gives anonymous bind; `-U 'corp\user'` for domain accounts.

2. **Open a session on a share:**
```bash
$ smbclient //192.168.1.10/public -U user -p 445
```

3. **Inside the shell — browse and pull files:**
```bash
> ls
> cd backup
> get secret.txt
> mget *.zip
> recurse
> prompt
```
+ `prompt` disables overwrite prompts, `recurse` makes mget / mput walk subdirs.

4. **Transfer binary files safely with case-insensitive names:**
```bash
> put exploit.exe 'C$\Temp\signed.exe'
> get 'Documents\Important\notes.pdf'
```

5. **Pass-the-hash with an NTLM hash:**
```bash
$ smbclient //192.168.1.10/C$ -U 'admin%<NT-hash>' --pw-nt-hash
```

6. **Alternative without smbclient — nmap script variant:**
```bash
$ nmap -p 445 --script smb-enum-shares.nse --script-args smbusername=user,smbpassword=Passw0rd! 192.168.1.10
```
+ use `-p 139` too on old Samba / Windows XP.

## Options
+ *-L //IP*    : list shares instead of opening one.
+ *-U*         : username (optionally `%password`, use `%<hash>` + `--pw-nt-hash` for NTLM).
+ *-N*         : no password prompt (anonymous).
+ *-d*         : debug level / `-m SMB2`/-m SMB3 to force a protocol level.
+ *-p*         : SMB port (default 445; legacy = 139).
+ *--pw-nt-hash* : treat the password field as an NT hash.

## Notes
+ On Kali: `apt install smbclient`; on Arch `sudo pacman -S smbclient`.
+ Inside the shell, `help` prints the full command set; `lstat`, `open`, `readfile` are handy pinned reads.
+ Authentication failure (or mangled hashes) usually means `--pw-nt-hash` is missing.
+ `get *` behaves oddly — combine `recurse` + `prompt` + `mget *` for full grabs.
+ For GUI-free automation lean on impacket `smbserver.py` for the opposite direction (hosting a share).
