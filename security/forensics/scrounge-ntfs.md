# Introduction
+ scrounge-ntfs saves data from NTFS partitions when filesystem structures are partially damaged.
+ It reads the master file table (MFT) and copies each file it can find into an output directory tree.
+ It works from partition geometry given on the command line; the listing mode reports that geometry for you.
+ Not a deleted-file carver: it recovers data still reachable through the filesystem metadata.

# Commands
1. **List the NTFS partitions and their start/end sectors:**
```bash
$ sudo scrounge-ntfs -l /dev/sdb
```
+ This prints the offsets you will need in the next step.

2. **Recover files from an NTFS partition by sector offsets:**
```bash
$ sudo scrounge-ntfs -d /tmp/out /dev/sdb 2048
```
+ The starting sector (and optionally the ending sector) comes from -l; -d selects where recovered data lands.

3. **Recover with both start and end offsets for an exact partition image:**
```bash
$ sudo scrounge-ntfs -d /tmp/out /dev/sdb 2048 1026048
```

## Options
+ *-l*       : list partition data (start/end offsets) from the device
+ *-d <dir>* : output directory for recovered files

## Notes
+ On Kali: `apt install scrounge-ntfs`.
+ On Arch: install via AUR (`yay -S scrounge-ntfs`).
+ If the partition table is gone entirely, recover the offsets with testdisk.md (this folder) first.
+ Recovered files may still have odd permissions — copy them out as root.
