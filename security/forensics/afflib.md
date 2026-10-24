# Introduction
+ afflib is the toolkit behind AFF (Advanced Forensic Format), an open disk-image format that stores metadata pages next to the raw data.
+ affcat dumps an AFF image (or a single segment of it) as raw bytes on stdout.
+ This is useful to hand an AFF image to tools that only read raw images.
+ Other tools in the set: affinfo, affuse, affverify.

# Commands
1. **Dump an AFF image to a raw file:**
```bash
$ affcat image.aff > image.raw
```
+ affcat writes to stdout, so redirect it where you want the raw image.

2. **List the segments (pages) inside the AFF file:**
```bash
$ affcat -l image.aff
```
+ Useful to see metadata segments and verify the file is a real AFF image.

3. **Print the image's metadata and stored hashes:**
```bash
$ affinfo image.aff
```
+ affinfo shows the AFF metadata pages, including any hashes recorded at acquisition time.

## Options
+ *-l* : list the segments of the AFF file instead of dumping data
+ *-a* : treat the file as raw and copy it as-is

## Notes
+ On Kali: `apt install afflib-tools` (the package providing affcat/affinfo/affuse).
+ On Arch: install via AUR (`yay -S afflib`).
+ affverify checks the integrity of an AFF image; affuse mounts one via FUSE.
+ Convert AFF to raw before feeding tools that need plain dd files.
