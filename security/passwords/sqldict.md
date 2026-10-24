# Introduction
+ sqldict is a small GUI tool that performs a dictionary attack against SQL Server (MSSQL) authentication.
+ It tries username/password combinations from a wordlist against the `sa` or other SQL logins.
+ Graphical interface only - there is no meaningful CLI mode.

# Commands
1. **Launch the GUI:**
```bash
$ sqldict
```
+ A window opens with fields for host, port, and credentials to attempt.

2. **Typical workflow inside the GUI:**
```bash
host: 192.168.1.10  port: 1433
username wordlist: users.txt
password wordlist: pass.txt
```
+ Load both lists, then press the start/attack button.

3. **Point it at a named instance:**
```bash
Use the "Instance" field, e.g. SQLEXPRESS, port 1433 or dynamic port.
```

4. **Restrict to just the sa account (common target):**
```bash
Set username to "sa", load only a password wordlist.
```

## Notes
+ On Kali: `apt install sqldict` (Kali repo).
+ On Arch: `yay -S sqldict` (install via AUR).
+ GUI-only tool, requires an X display; for scripted attacks prefer `patator mssql_login` or `medusa -M mssql`.
+ Default SQL Server port is 1433; named instances may use dynamic ports.
+ Windows-only features (like integrated auth) are out of scope - it attacks SQL logins.
