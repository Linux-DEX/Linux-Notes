# Introduction
+ mdb-sql is a SQL shell from the mdbtools suite for talking to Microsoft Access databases (.mdb / .accdb).
+ It gives you a mini SQL interpreter over the JET engine file format, entirely from Linux — no Access or Windows needed.
+ Pairs with the other mdbtools helpers (`mdb-tables`, `mdb-schema`, `mdb-export`) for discovery and dump workflow.
+ Handy in engagements when you find a forgotten .mdb full of app data or credentials on a share.

# Commands
1. **List the tables inside an Access database first:**
```bash
$ mdb-tables inventory.mdb
```
+ Prints every table name — you need these before querying, since .mdb table names are often odd (spaces, capitals).

2. **Open the database in the SQL shell:**
```bash
$ mdb-sql inventory.mdb
```
+ Drops you into a `1 =>` prompt; `list tables` and `describe customers` work as built-ins inside the shell.

3. **Query a table straight from the shell:**
```bash
$ mdb-sql -p inventory.mdb -e "SELECT * FROM customers"
```
+ `-e` executes the SQL instead of entering interactive mode, handy for scripting.

4. **Inspect column types before writing queries:**
```bash
$ mdb-schema inventory.mdb
```
+ Dumps CREATE TABLE statements — the quickest way to see the full schema.

5. **Dump a whole table to CSV for reporting:**
```bash
$ mdb-export inventory.mdb customers > customers.csv
```

## Options
+ `-p` — turn on the "pretty" column-aligned output (default in interactive mode anyway).
+ `-e "SQL"` — execute one statement and exit (script-friendly).
+ `-F` — disable the footer (row count line) in output.
+ `-H` — treat empty fields as HTML-safe (escape) when exporting.

## Notes
+ Install on Kali: `apt install mdbtools` (mdb-sql ships inside mdbtools).
+ Arch: `pacman -S mdbtools` (community repo) or `yay -S mdbtools-git` for newer.
+ Not full SQL: complex joins and subqueries are flaky — export to CSV with `mdb-export` and load into sqlite for real analysis.
+ Case matters a lot: quote table names exactly as `mdb-tables` shows them.
+ Old JET3 (.mdb from Access 97) files sometimes need `mdb-tables -1` trickery; mdbtools handles JET3/JET4.
