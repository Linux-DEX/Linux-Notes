# Introduction
+ recoverjpeg carves JPEG images out of raw files, images and devices by signature.
+ It is a single-purpose serial carver, good for SD card dumps and disk images.
+ Its small tool set keeps it fast: no config files are needed to carve jpegs.
+ A companion script `sort-recoverjpeg.pl` (shipped with it) sorts results into directories by content type.

# Commands
1. **Carve jpegs from an image:**
```bash
$ recoverjpeg -d /tmp/jpg_out image.dd
```
+ -d sets the directory where pictures are written; each file is named like image_dd-0xxxx.jpg.

2. **Do not spend more than N bytes past a file's end marker:**
```bash
$ recoverjpeg -m 100k -d /tmp/jpg_out image.dd
```
+ -m prevents one carved image from swallowing the following file whole.

3. **Choose the scan block size:**
```bash
$ recoverjpeg -b 512 -d /tmp/jpg_out image.dd
```
+ -b is the size of the blocks scanned; larger blocks are faster but can miss short files.

## Options
+ *-d <dir>* : output directory for recovered images
+ *-b <n>*   : block size in bytes used while scanning
+ *-m <n>*   : maximum bytes of garbage tolerated past a file's end marker

## Notes
+ On Kali: `apt install recoverjpeg`.
+ On Arch: `sudo pacman -S recoverjpeg`.
+ Recover jpeg only; use `scalpel` or `foremost` (both in this folder) for more formats.
+ After carving, run the shipped `sort-recoverjpeg.pl` script to sort likely-valid images from noise.
