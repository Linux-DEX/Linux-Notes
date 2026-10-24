# Introduction
+ Autopsy is the graphical digital forensics platform built on top of The Sleuth Kit.
+ The classic Unix version is a CGI web front-end: cases are created in a browser and analyzed with Sleuth Kit tools behind them.
+ It reads disk images (raw dd, E01 via libewf) and partitions, linking Sleuth Kit tools behind a case dashboard.
+ The modern Autopsy 4 is Windows-only; on Linux/Kali you get this Perl-based web UI.

# Commands
1. **Start the web interface (needs root for image access):**
```bash
$ sudo autopsy
```
+ Then point a browser at http://localhost:9999/autopsy to create a case and add a disk image.

2. **Open the interface in your browser:**
```bash
$ xdg-open http://localhost:9999/autopsy
```
+ The case database and bookmark evidence live under the aut/ directory it creates.

Typical workflow:
+ Create a case, add a host, then add the disk image path (dd, E01) and let it load the filesystem.
+ Use the Analyze menu: directory browsing, file-by-file examination, timeline, keyword search, hash lookups.
+ Keyword searches and viewed file evidence persist with the case for later reporting.
+ All heavy lifting (mmls, fls, icat) is done by The Sleuth Kit; Autopsy just exposes it in the browser.
+ The image file must be readable by root: mount or copy it with correct permissions before adding.
+ Keep the browser on localhost — the web UI has no real authentication.

## Notes
+ On Kali: `apt install autopsy`.
+ On Arch: install via AUR (`yay -S autopsy`).
+ It depends on the Sleuth Kit binaries (see security/forensics/sleuthkit.md) and on Java.
+ Everything is done over localhost on port 9999; keep it off the network unless intended.
+ For pure CLI analysis on Linux, mmls/fls/mmcat from the sleuthkit note are quicker per-task.
