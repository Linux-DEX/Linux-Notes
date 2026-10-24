# Introduction

+ jSQL Injection is a lightweight Java GUI for automatic SQL injection detection and database extraction.
+ Supports many databases (MySQL, MS SQL, PostgreSQL, Oracle, SQLite...) and many injection types (UNION, error, blind, time-based).
+ Extra goodies: file reading/writing, admin page finder, brute-forcer, and an included terminal that spawns an OS shell.
+ Point-and-click — the easiest option for GUI-focused testers who don't want to hand-craft queries.

# Commands

1. **Launch jSQL:**
```bash
$ jsql
```
+ It opens a Swing GUI; the `Injection` panel is the main window.

2. **Run manually from the JAR (if not symlinked on PATH):**
```bash
$ java -jar jsql-injection.jar
```

3. **Setup an injection in the GUI:**
+ Paste `http://target.com/page.php?id=1` into the URL field, press *Connect* — jSQL finds vulnerable params automatically.
+ Choose database, then switch to *Database* tab to browse tables and dump rows.

4. **Pull an OS shell (when DB user has file privileges):**
```bash
$ # GUI: Configuration tab -> check "Allow.Perform ascending / SHOW SHELL"
```
+ The *Terminal / Shell* panel opens or reads remote files (e.g. `AND LOAD_FILE('/etc/passwd')`).

5. **Save a session for later:**
+ Use *Data* tab -> right-click -> *Save* to export dumped data as JSON/CSV.

## Options

+ Injection modes: UNION, error-based, blind, time-based — pick from the dropdown on the Injection tab.
+ Strategy panel: toggle "ascending" vs chunked reads for faster dumps.
+ Databases panel: switch which backend (MySQL/MSSQL/...) if auto-detect misfires.
+ Settings tab: set proxy, timeout, and character encoding.

## Notes

+ Best for slow-blind injection — jSQL handles retries and chunking of long strings well.
+ Requires Java 8+ on the system; if the app fails to start, check `java -version`.
+ Windows-specific flags (e.g. admin page fuzzer) live in extra tabs — explore the menus.
+ Kali: `apt install jsql` (repository package patched for Java compatibility).
+ Arch: `yay -S jsql-injection` (AUR) or download the JAR from github.com/ron190/jsql-injection.
