# Introduction
+ Legba is a fast multi-protocol brute-forcer written in Rust, inspired by patator/hydra concepts.
+ Supports dozens of protocols: SSH, HTTP, SMB, VNC, MQTT, FTP, DNS, databases, and more.
+ Uses async I/O for high concurrency with a small resource footprint.

# Commands
1. **Brute force SSH:**
```bash
$ legba ssh --host 192.168.1.10 --username root --password pass.txt
```
+ `--password` takes a file when the value looks like a file path (wordlist mode).

2. **Brute force HTTP POST login form:**
```bash
$ legba http --host example.com --login-form '/login:user=USER,PASS' --users users.txt --passwords pass.txt
```

3. **Brute force SMB:**
```bash
$ legba smb --host 192.168.1.10 --username users.txt --password pass.txt
```

4. **Brute force VNC password only (no username):**
```bash
$ legba vnc --host 192.168.1.10 --password pass.txt
```

5. **Brute force MQTT auth:**
```bash
$ legba mqtt --host broker.example.com --username users.txt --password pass.txt
```

6. **See all available modules:**
```bash
$ legba -h
```

## Options
+ *--host <h>*      : Target host (module decides default port).
+ *--username <arg>*: Single username or a username file.
+ *--password <arg>*: Single password or a password file.
+ *--users <file>*  : Explicit username list.
+ *--passwords <file>* : Explicit password list.
+ *-c <n>*          : Concurrency/worker count.

## Notes
+ On Kali: `apt install legba` (available in recent Kali repos).
+ On Arch: `yay -S legba` (install via AUR); alternatively build from GitHub with `cargo install`.
+ Fast tool - lower concurrency if the service starts rate-limiting you.
+ Check `legba <module> -h` for module-specific flags like TLS options or form templates.
+ Good modern alternative when hydra/medusa timing gets in your way.
