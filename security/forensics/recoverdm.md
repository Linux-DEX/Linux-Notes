# Introduction
+ recoverdm rescues data from damaged devices and files and writes it to an output image.
+ It handles device types (floppy, hard disk, CD-ROM) and drives that return read errors.
+ Output goes to a file or device; you later woodಗ cut/parse that image with carving tools.
+ It is a simple serial scanner that has been in the Linux repos for years.

# Commands
1. **Dump a damaged drive to an image:**
```bash
$ sudo recoverdm -t raw -i /dev/sdb -o /tmp/image.raw
```
+ -t sets the input type: raw, floppy, hdd or cd; -i the source and -o the output file.

2. **Retry failed sectors a few times before moving on:**
```bash
$ sudo recoverdm -t hdd -i /dev/sdb -o /tmp/image.raw -n 5
```
+ -n sets how many passes it makes over each unreadable block.

3. **Rescue a CD-ROM:**
```bash
$ sudo recoverdm -t cd -i /dev/sr0 -o /tmp/disc.bin
```

## Options
+ *-i <dev|file>*  : input device or file
+ *-o <file>*      : output file
+ *-t <raw|floppy|hdd|cd>* : the type of the source, which tunes the error handling
+ *-n <num>*       : number of retries for unreadable blocks

## Notes
+ On Kali: `apt install recoverdm`.
+ On Arch: install via AUR (`yay -S recoverdm`).
+ The output is a raw image; carve it with scalpel or magicrescue (in this folder) to get readable files back.
+ For modern failing hard disks, ddrescue.md in this folder is usually the better tool.
