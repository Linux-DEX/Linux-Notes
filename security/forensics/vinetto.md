# Introduction
+ vinetto examines Windows Thumbs.db files — the thumbnail caches Explorer keeps per folder.
+ It lists the thumbnails, their original filenames and timestamps, then exports the JPGs.
+ Valuable when users deleted files that still had cached previews in Thumbs.db.
+ It works without Windows and handles partially corrupted thumbs databases.

# Commands
1. **List what a Thumbs.db contains:**
```bash
$ vinetto /mnt/ntfs/Windows/Thumbs.db
```
+ Prints thumbnail index, filename and timestamp lines to stdout.

2. **Extract the images into an output directory:**
```bash
$ vinetto -o /tmp/thumbs /mnt/ntfs/Thumbs.db
```
+ -o writes each cached thumbnail as a JPG into the directory.

3. **Extract and keep the report listing with it:**
```bash
$ vinetto -H -o /tmp/thumbs /mnt/ntfs/Thumbs.db
```
+ Also produce the HTML report linking each exported image to its original filename.

## Options
+ *-o <dir>* : output directory for the extracted thumbnails
+ *-H*       : also write an HTML report of the extracted images

## Notes
+ On Kali: `apt install vinetto`.
+ On Arch: install via AUR (`yay -S vinetto`).
+ Thumbs.db files are often found in the recycle bin or carved from disk images — vinetto reads those copies too.
+ Windows Vista+ also uses thumbcache_*.db in the user profile; vinetto targets Thumbs.db specifically.
