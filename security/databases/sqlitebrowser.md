# Introduction
+ DB Browser for SQLite (sqlitebrowser) is a visual GUI for creating, inspecting and editing SQLite database files.
+ Browse table data in a spreadsheet-style grid, edit records in place, design schemas, run raw SQL, and import/export CSV.
+ On a pentest it's the fastest way to eyeball an app's discovered .db file — browser profiles, app data, exported drone/phone dumps.
+ Write capability means you can also *modify* a database (flip a flag, reset a trial, seed data) instead of just reading it.

# Commands
1. **Open a database file from the shell:**
```bash
$ sqlitebrowser users.db
```
+ Also works with any extension: `.sqlite`, `.sqlite3`, `.db3` — SQLite ignores extensions.

2. **Open the app with a specific table context (BDB database tab on load):**
```bash
$ sqlitebrowser --new users.db
```
+ Creates a fresh empty DB if none exists — handy for lab scaffolding.

3. **Open a copy when you're afraid of corrupting evidence:**
```bash
$ cp evidence.db /tmp/work.db
$ sqlitebrowser /tmp/work.db
```
+ The GUI writes changes immediately; never open originals directly.

4. **Run SQL inside the GUI:** open "Execute SQL" tab and type:
```bash
SELECT name, email FROM users WHERE password LIKE 'pass%';
```
+ The SQL tab shares the CLI dialect, so queries port straight over from [[linux/sqlite]].

5. **Import a CSV into a new table:** File → Import → Table from CSV file.

6. **Inspect a browser artifacts dump (lab favourite):**
```bash
$ sqlitebrowser ~/.mozilla/firefox/*.default/places.sqlite
```
+ History, bookmarks and cookies live in there — good training data.

## Options
+ `--new FILE` — create/open an empty database if the file doesn't exist.
+ `--type TABLE` — open showing the browse table named TABLE.
+ `-s/-t/-p FILE` — open in SQL tab / browse table / plot tab directly.
+ GUI-first: most knobs live in menus, not flags.

## Notes
+ Install on Kali: `apt install sqlitebrowser`.
+ Arch: `pacman -S sqlitebrowser`.
+ Cross-reference: the repo's CLI walk-through lives in [[linux/sqlite]] — use that for servers/scripts and this GUI for hands-on digging.
+ Deleted-open-writes warning: it saves edits instantly on cell blur — no undo across tabs; work on copies.
+ Useful for CTF steg/forensics too: unknown .db files drag-drop right in and reveal schema immediately.
