# Introduction
+ myrescue extracts data from a disk while skipping unreadable blocks, so a damaged drive yields the most data in the least time.
+ It records which blocks were skipped, and those can be retried in later passes.
+ It is a small CLI tool with no GUI; a separate stat helper maps what was recovered.
+ Designed around whole-disk/partition rescue where a fast first pass beats perfect completeness.

# Commands
1. **Extract an image of the device:**
```bash
$ sudo myrescue /dev/sdb /tmp/part.img
```
+ Start here: it copies the readable blocks and marks the bad ones.

2. **Map what got recovered:**
```bash
$ myrescue-stat /tmp/part.img
```
+ Shows a per-block map, including the still-empty and bad areas, so you know if a deeper pass is worthwhile.

3. **Work on a partition range rather than the whole disk:**
```bash
$ sudo myrescue /dev/sdb1 /tmp/home.img
```
+ Typical use: rescue the home partition before the whole disk, when time is short.

## Notes
+ On Kali: `apt install myrescue`.
+ On Arch: install via AUR (`yay -S myrescue`).
+ myrescue's bad-block map allows escalation: rerun later and it re-tries only what it skipped.
+ For a fully polished mapfile-based tool on failing drives, see ddrescue.md in this folder.
