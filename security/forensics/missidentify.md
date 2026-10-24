# Introduction
+ missidentify lists Win32 PE executables that do not carry an .exe extension — mislabeled files.
+ It is fast, read-only and recurses a directory tree on a disk, image or mounted share.
+ Useful after file carving, because carved executables keep no extensions.
+ It just prints paths; feed them to file and readpe to identify them further.

# Commands
1. **Scan a directory recursively:**
```bash
$ sudo missidentify -r /mnt/case
```
+ Use a mounted forensic image; there's no need for a disk image file as direct input.

2. **Deduplicate and count the findings:**
```bash
$ sudo missidentify -r /mnt/case | sort -u | wc -l
```
+ Add sort/uniq when you scan several trees and want the union.

3. **Feed the finds straight into pev for headers:**
```bash
$ sudo missidentify -r /mnt/case | head -1 | xargs readpe
```
+ Chain into readpe.md (this folder) to inspect the first hit quickly.

## Options
+ *-r* : scan recursively into subdirectories

## Notes
+ On Kali: `apt install missidentify`.
+ On Arch: install via AUR (`yay -S missidentify`).
+ Expect false positives: some PE files found are components (DLLs embedded in installers).
+ Confirm hits with `file` and readpe.md in this folder.
