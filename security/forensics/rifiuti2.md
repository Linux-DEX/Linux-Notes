# Introduction
+ rifiuti2 examines Windows Recycle Bin directories during forensic analysis.
+ Win9x/2000/XP kept trashed-file metadata in a single INFO2 file; Vista and newer use individual $I files.
+ It reports the original path, deletion timestamps, drive and size of each trashed file.
+ It is a standalone parser; it does not need the Windows registry or other files.

# Commands
1. **Parse an XP-era INFO2 file:**
```bash
$ rifiuti2 INFO2
```

2. **Parse Vista-era $I files (one or more as arguments):**
```bash
$ rifiuti2 $I*
```
+ On Vista and later the recycler folder contains one $I file per trashed item; hand them all to rifiuti2.

3. **Get ASCII output and file sizes:**
```bash
$ rifiuti2 -a -s INFO2
```
+ -a forces ASCII output instead of UTF-8; -s shows file size details.

## Options
+ *-a*        : output in ASCII instead of UTF-8
+ *-s*        : display file size information
+ *-z <TZ>*   : use a specific timezone (e.g. "Asia/Calcutta") for the timestamps

## Notes
+ On Kali: `apt install rifiuti2`.
+ On Arch: install via AUR (`yay -S rifiuti2`).
+ INFO2 sits at the root of the recycler; $I files live in per-SID user subfolders beneath it.
+ Copy the INFO2/$I files out and parse copies — parsing in place risks touching evidence.
