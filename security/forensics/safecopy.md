# Introduction
+ safecopy copies data out of media with bad or blocked sectors, as much as it can read without giving up.
+ It runs in "stages": a fast pass first, then progressively deeper attempts on the unreadable areas.
+ It can resume an interrupted copy, so a damaged disk can be read over many runs.
+ Comes from the Linux repos with no GUI; designed for damaged hard drives, CD-ROMs and floppies.

# Commands
1. **Copy a failing disk with the default pass:**
```bash
$ sudo safecopy /dev/sdb /tmp/part.img
```
+ Interrupted or partial copies resume where they left off if you run the same command again.

2. **Push deeper with the incremental stages on very damaged media:**
```bash
$ sudo safecopy --stage1 /dev/sdb /tmp/part.img
$ sudo safecopy --stage2 /dev/sdb /tmp/part.img
$ sudo safecopy --stage3 /dev/sdb /tmp/part.img
```
+ stage1 skips bad blocks quickly; stage2 works on the marked bad map; stage3 does the slow block-by-block fight for the rest.

3. **Debug a copy that fails too early:**
```bash
$ sudo safecopy --stage1 --debug /dev/sdb /tmp/part.img
```

## Options
+ *--stage1 / --stage2 / --stage3* : incremental recovery passes
+ *--debug*         : verbose logging of read errors and retries
+ *-f*              : force continuation after a full set of retries

## Notes
+ On Kali: `apt install safecopy`.
+ On Arch: install via AUR (`yay -S safecopy`).
+ Run each stage in order; stage3 is very slow, so start with stage1 to get most data quickly.
+ Carve the finished image with scalpel or magicrescue (both in this folder) to get files back.
+ Also see ddrescue.md in this folder for mapfile-based imaging of failing disks.
