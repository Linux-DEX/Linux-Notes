# Introduction
+ ext4magic recovers deleted or overwritten files from ext3/ext4 filesystems using filesystem metadata and the journal.
+ It can filter recoveries by deletion or I-node timestamp, restore file versions, or rebuild from a saved metadata dump.
+ It works on a device or a copy of it; output must go to another filesystem.
+ Tracks an inode cycle reference: files deleted within configurable time windows.

# Commands
1. **Recover all deleted files to /tmp/recover:**
```bash
$ sudo ext4magic /dev/sdb1 -r -d /tmp/recover
```
+ -r targets files deleted in its default time window (last 24 hours); -d is the output directory and must be on another filesystem.

2. **Recover files deleted after a specific epoch time:**
```bash
$ sudo ext4magic /dev/sdb1 -r -a 1631026800 -d /tmp/recover
```
+ -a/-b take Unix timestamps or human formats like "1d2h" (delete-time after/before the filter).

3. **Use journal metadata for very recent deletions:**
```bash
$ sudo ext4magic /dev/sdb1 -j /dev/sdb1 -m -d /tmp/recover
```
+ -m recovers files whose metadata has not yet left the journal; -j names the journal (device or copy file).

## Options
+ *-r* / *-R* : recover deleted files / recover everything (including not-deleted) from the metadata
+ *-m*        : recover the recently deleted using metadata still in the journal
+ *-d <dir>*  : output directory (different filesystem)
+ *-a / -b*   : filter window: deleted after / before this timestamp
+ *-j <file>* : journal device file to read metadata from

## Notes
+ On Kali: `apt install ext4magic`.
+ On Arch: install via AUR (`yay -S ext4magic`).
+ Best results when the disk is mounted read-only or copied dd-style first.
+ Use `extundelete` (this folder) when ext4magic's metadata path fails; the two tools cover each other's gaps.
