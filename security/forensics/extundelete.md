# Introduction
+ extundelete parses ext3/ext4 filesystem metadata to recover deleted files.
+ Unlike carvers, it uses inode/journal data to rebuild files as complete as possible, with names and paths.
+ Run it only when the partition is unmounted or mounted read-only, and write recovery output to another disk.
+ It needs the source device (or a copy image of the source disk) as input.

# Commands
1. **Restore every recoverable deleted file:**
```bash
$ sudo extundelete /dev/sdb1 --restore-all
```
+ Restore onto a different disk: output lands in ./RECOVERED_FILES.

2. **Restore a single file by its original path:**
```bash
$ sudo extundelete /dev/sdb1 --restore-file Documents/report.pdf
```

3. **Restore only files deleted after a given Unix epoch time:**
```bash
$ sudo extundelete /dev/sdb1 --after 1631026800 --restore-all
```
+ epoch (shell date +%s syntax) filtering narrows the recovery to a known incident period.

## Options
+ *--restore-all* / *--restore-file* / *--restore-directory* : restore everything / one file / one directory
+ *--after <epoch>* : only files whose deletion time is after this Unix timestamp
+ *--output-dir* : directory to dump restore files into

## Notes
+ On Kali: `apt install extundelete`.
+ On Arch: install via AUR (`yay -S extundelete`).
+ Success depends on how much metadata is still intact in the journal — stop writing to the disk immediately.
+ Modern ext4 with extents sometimes defeats extundelete; ext4magic.md in this folder is the complement.
