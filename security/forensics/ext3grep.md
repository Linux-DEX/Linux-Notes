# Introduction
+ ext3grep digs through an ext3 filesystem image or device to recover deleted files.
+ It builds its view of deleted files from the inodes and block pointers still on disk, and reads the filesystem's journal.
+ It offers a search interface (by name, inode, or offset) and a restore mode for any found matching entries.
+ ext3-only; use extundelete or ext4magic (both in this folder) for ext4 partitions.

# Commands
1. **Restore every recoverable deleted file:**
```bash
$ sudo ext3grep --restore-all /dev/sdb1
```
+ Files land under ./RESTORED_FILES; make sure the current running directory you run it from has room for them.

2. **List deleted files whose name matches a string:**
```bash
$ sudo ext3grep --search 'report' /dev/sdb1
```
+ Combine --search with a --restore-file path for surgical recovery instead of full restore-all.

3. **Restore only files deleted after a given Unix epoch time:**
```bash
$ sudo ext3grep --after 1631026800 --restore-all /dev/sdb1
```

## Options
+ *--restore-all*            : recover deleted files below the root
+ *--restore-file <path>*    : recover a single file by its path
+ *--search <string>*        : list files whose name contains string
+ *--after / --before*       : deletion-time window in Unix epoch seconds
+ *--show-journal-inodes*    : show old versions of a file from the journal

## Notes
+ On Kali: `apt install ext3grep`.
+ On Arch: install via AUR (`yay -S ext3grep`).
+ Work on a dd copy image of the device rather than the live partition.
+ ext3grep is read-only on the source and can take a long full-disk scan on large images.
+ For modern ext4, prefer the utls in extundelete.md / ext4magic.md also in this folder.
