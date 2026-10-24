# Introduction
+ Scalpel is a fast, filesystem-agnostic file carver.
+ It reads header/footer signatures from a config file and links them together to define file types.
+ It is threaded and profiled for speed on large images, and is invoked with any number of image files.
+ Kali ships a full signature config; you typically trim it to the types you care about.

# Commands
1. **Carve files from an image using scalpel.conf:**
```bash
$ scalpel image.dd -o /tmp/carve_out
```
+ The output directory must not exist, or must already exist and be empty.

2. **Point at a custom config with fewer file types:**
```bash
$ scalpel -c /etc/scalpel/scalpel.conf image.dd -o /tmp/out
```
+ Edit scalpel.conf to uncomment only jpg, pdf, zip and so on — fewer types means faster and cleaner output.

3. **Carve files with embedded types and unallocated NTFS/FAT handling:**
```bash
$ scalpel -e -q image.dd -o /tmp/out
```
+ -e performs embedded JPG carving (jpg inside jpg, e.g. in thumbnails); -q carves only from cluster boundaries.

## Options
+ *-c <file>* : signature config file to use
+ *-o <dir>*  : output directory (empty or nonexistent)
+ *-e*        : carve embedded JPG files
+ *-q*        : carve only at sector/cluster boundaries

## Notes
+ On Kali: `apt install scalpel`.
+ On Arch: install via AUR (`yay -S scalpel`).
+ Carving always yields false positives; sort output by extension and validate with `file`.
+ Pair with foremost.md in this folder, or search the carved output with grep for context strings.
