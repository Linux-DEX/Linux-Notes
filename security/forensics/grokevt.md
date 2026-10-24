# Introduction
+ grokevt reads Windows event log (.evt) files from pre-Vista systems.
+ It is a script suite: grokevt-builddb, grokevt-parselog, grokevt-findlogs, plus printlog/dumplog helpers.
+ grokevt-builddb harvests message DLLs and registry data from a Windows directory to translate event IDs into text.
+ Reads .evt only — the Vista+ .evtx format needs a different parser (e.g. evtx/csv libraries).

# Commands
1. **Build a message database from a mounted Windows tree:**
```bash
$ sudo grokevt-builddb /mnt/win /tmp/evt-db
```
+ The first path is the Windows directory (with system32 DLLs and registry) taken from the image; the second is where the database is written.

2. **Parse an event log against that database:**
```bash
$ grokevt-parselog -b /tmp/evt-db /mnt/win/system32/config/AppEvent.Evt
```
+ -b names the database from step 1; the log file path is the .evt you want to read.

3. **Find hidden or embedded .evt files in an image or directory:**
```bash
$ sudo grokevt-findlogs /mnt/case
```
+ Scans a directory tree (or raw file) for .evt signatures and prints paths.

## Options (grokevt-parselog)
+ *-b <db>*     : message database directory built by grokevt-builddb
+ *-m*          : print only the log's metadata summary

## Notes
+ On Kali: `apt install grokevt`.
+ On Arch: install via AUR (`yay -S grokevt`).
+ builddb needs a real Windows source tree (even a partial one) — the message DLLs are what give readable event text.
+ Without the database, events parse but appear with raw event IDs instead of human messages.
+ For .evtx files use Python's Evtx library or the wevtx forensics tools instead.
