# Introduction
+ Patator is a multi-purpose brute-forcer built as a Python script with dozens of login modules.
+ Each module talks to a different protocol (ssh, ftp, mysql, ldap, http, smtp, rdp...).
+ Its flexibility comes from treating input as `keyword=value` pairs you compose per module.

# Commands
1. **Brute force SSH:**
```bash
$ patator ssh_login host=192.168.1.10 user=FILE0 password=FILE1 0=users.txt 1=pass.txt
```
+ `FILE0`/`FILE1` are first-iteration markers matched by trailing `0=`/`1=` files.

2. **Brute force FTP:**
```bash
$ patator ftp_login host=192.168.1.10 user=FILE0 password=FILE1 0=users.txt 1=pass.txt
```

3. **Brute force an HTTP POST login form:**
```bash
$ patator http_fuzz url=http://example.com/login method=POST body='user=FILE0&pass=FILE1' 0=users.txt 1=pass.txt -x ignore:code=401
```
+ `-x ignore:` filters responses that are failures (e.g. 401 codes).

4. **List every module and the fields each one accepts:**
```bash
$ patator -h
```
+ Run `patator <module> -h` for that module's own detailed option list.

5. **Retry passwords to handle flaky services:**
```bash
$ patator ssh_login host=192.168.1.10 user=FILE0 password=FILE1 0=users.txt 1=pass.txt --max-retries=2
```

## Options
+ *host=* / *url=*  : Target host or URL (module dependent).
+ *user=FILE0*      : Field filled from file slot 0.
+ *password=FILE1*  : Field filled from file slot 1.
+ *0=<file> 1=<file>* : Files bound to FILE0/FILE1 markers.
+ *-x <filter>*     : Ignore/act on certain responses (code, messages, sizes).
+ *--max-retries*   : Retry count for flaky connections.
+ *-t <n>*          : Max concurrent threads.

## Notes
+ On Kali: `apt install patator`.
+ On Arch: `yay -S patator` (install via AUR).
+ Read each module's help (`patator ssh_login -h`) before composing command lines.
+ Filter with `-x` aggressively, or you'll drown in valid-looking responses.
+ Different modules accept very different field names - the pairs above are just examples.
