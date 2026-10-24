# Introduction
+ magicrescue scans a raw image or device for magic byte patterns defined in "recipe" files and extracts the matching files.
+ Recipes live in /usr/share/magicrescue/recipes and cover jpeg, jpg, mp3, gzip, png, mbox, doc and more.
+ It is filesystem-agnostic: any file or block device works, whatever was on it.
+ Filter programs inside recipes let you validate candidates before saving them.

# Commands
1. **Carve common formats from an image:**
```bash
$ magicrescue -r /usr/share/magicrescue/recipes -d /tmp/out image.dd
```
+ -d must be on a different filesystem than the source; it also avoids overwriting an existing directory if repeated with the same -d.

2. **Use just two recipes (JPEG variants):**
```bash
$ magicrescue -r /usr/share/magicrescue/recipes/jpeg-jfif -r /usr/share/magicrescue/recipes/jpeg-exif -d /tmp/out image.dd
```
+ -r is repeatable; recipes given individually are used exclusively.

3. **Log what it finds while carving:**
```bash
$ magicrescue -r /usr/share/magicrescue/recipes -d /tmp/out image.dd | tee recovered.log
```
+ stdout lists each recovered file with its byte offset, good for case notes.

## Options
+ *-r <recipe>* : recipe file or directory; repeatable
+ *-d <dir>*    : output directory (must be on another filesystem)

## Notes
+ On Kali: `apt install magicrescue`.
+ On Arch: `sudo pacman -S magicrescue`.
+ Read `man magicrescue` for the recipe format — custom recipes are just a header regex, a footer regex and an optional filter.
+ Output filenames are derived from the byte offsets where each file was found — keep the offset in your case notes.
