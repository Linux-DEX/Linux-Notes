# Introduction
+ dc3dd is the US DoD Cyber Crime Center's forensic version of GNU dd.
+ It hashes the data while it copies, so the image is verifiable in a single pass.
+ It prints a live progress meter, which plain dd does not.
+ It can split the output into multiple files and hash each piece separately.

# Commands
1. **Image a disk and log a SHA-256 hash on the fly:**
```bash
$ sudo dc3dd if=/dev/sdb of=/tmp/image.dd hash=sha256 log=hash.log
```
+ if= is the source, of= the destination image, and log= records progress messages plus the hash.

2. **Split the image into 2 GiB pieces with hashing:**
```bash
$ sudo dc3dd if=/dev/sdb ofs=/tmp/image.img.000 split=2G hashes=sha256 hashlog=/tmp/hash.log
```
+ ofs= names the first piece; later pieces get suffixes 001, 002, ...

3. **Image with a larger block size for speed:**
```bash
$ sudo dc3dd if=/dev/sdb of=/tmp/image.dd bs=4M hash=md5 log=hash.log
```

## Options
+ *if=* / *of=*        : source device and target image file
+ *hash=* / *hashes=*  : hash algorithm(s): md5, sha1, sha256, sha512
+ *log=*               : log file for progress messages and hashes
+ *hashlog=*           : hash log when writing pieces with ofs=/split=
+ *split=*             : size of each output piece
+ *pat=* / *tpat=*     : overwrite the device with a hex / text pattern instead of copying

## Notes
+ On Kali: `apt install dc3dd`.
+ On Arch: install via AUR (`yay -S dc3dd`).
+ Read from an unmounted disk, or better, from behind a hardware write blocker.
+ The hash in the log is your proof the image matches the disk; re-hash the image later and diff the two logs.
