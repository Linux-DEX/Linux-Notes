# Introduction
+ pasco parses Internet Explorer "index.dat" files, the cache/history stores used by IE up to IE9.
+ It prints the cached URLs it found with visited/deleted flags, in tab-separated columns.
+ Output is plain text, so it pipes cleanly into grep, sort or awk.

# Commands
1. **Parse an index.dat into a report file:**
```bash
$ pasco /root/history.txt index.dat
```
+ The first argument names the output file to write; the second is the index.dat to read.

2. **Filter the parsed entries for visited URLs:**
```bash
$ pasco /root/history.txt index.dat | grep -i http | sort -u
```
+ The tab-separated output makes grep/sort/awk pipelines straightforward.

3. **Pull deleted-entry flags only:**
```bash
$ pasco /root/history.txt index.dat | awk '{print $4"\t"$NF}' | sort -u
```
+ Column layout: URL, last-modified, accessed, deleted flag, type; adapt columns per index.dat kind.

## Options
+ (pasco takes only positional arguments: an output file and the index.dat file to parse.)

## Notes
+ On Kali: `apt install pasco`.
+ On Arch: install via AUR (`yay -S pasco`).
+ Old IE only: IE10+ and Edge switched to different stores (WebCache/ese databases).
+ index.dat files are often locked while in use — parse them from a disk image copy, not a live system's disk.
+ See galleta.md in this folder for IE cookie index.dat files.
