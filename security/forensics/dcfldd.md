# Introduction
+ dcfldd is a forensic fork of GNU dd, originally written by Nicholas Harbour.
+ It hashes while copying and prints block-based progress instead of dd's silence.
+ It supports several hash algorithms per pass and multiple output files in one run.
+ It can verify the written image by reading it back and comparing hashes.

# Commands
1. **Image a disk, hashing MD5 and SHA-256 in 1 MiB windows:**
```bash
$ sudo dcfldd if=/dev/sdb of=/tmp/image.dd.00 hash=md5,sha256 hashwindow=1M hashlog=/tmp/hash.log
```
+ hashwindow= computes a hash of every 1 MiB window for block-level verification; hashlog= collects them.

2. **Write one input to two output images in the same pass:**
```bash
$ sudo dcfldd if=/dev/sdb of=/tmp/copy_a.dd of=/tmp/copy_b.dd bs=4M hash=sha256
```

3. **Image and verify by reading the copy back while copying:**
```bash
$ sudo dcfldd if=/dev/sdb of=/tmp/image.dd.00 bs=4M vf=/tmp/image.dd.00 verifylog=/tmp/verify.log
```
+ vf= names the file to read back and compare against the source; results go to verifylog=.

## Options
+ *hash=*          : algorithms, comma separated (md5, sha1, sha256, sha512...)
+ *hashwindow=*    : size of each hashed block; per-block integrity hashes
+ *hashlog=*       : file receiving the hash results
+ *vf=*            : verification file read back during the copy
+ *verifylog=*     : log of verification results
+ *bs=* / *count=* : block size and number of blocks to copy

## Notes
+ On Kali: `apt install dcfldd`.
+ On Arch: `sudo pacman -S dcfldd`.
+ hashwindow gives per-block hashes, useful when suspect media may fail mid-copy.
+ For badly damaged disks GNU ddrescue is usually faster; dcfldd shines on intact media with on-the-fly hashing.
