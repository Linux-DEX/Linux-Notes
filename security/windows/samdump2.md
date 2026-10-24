# Introduction
+ samdump2 dumps Windows 2k / NT / XP / Vista password hashes from the SAM hive file offline.
+ Needs both the `SYSTEM` hive (bootkey / decryption key) and the `SAM` hive taken from a mounted or copied disk.
+ Output is LM/NT printed in pwdump format, ready to feed straight into john / hashcat.

# Commands
1. **Dump the local account hashes from a mounted disk:**
```bash
$ samdump2 SYSTEM SAM
```
+ password files come from `Windows/System32/config/` on the Windows partition.

2. **Read the hives from a mounted Windows partition:**
```bash
$ mount -t ntfs-3g /dev/sda1 /mnt
$ samdump2 /mnt/Windows/System32/config/SYSTEM /mnt/Windows/System32/config/SAM
```

3. **Save the output for cracking and crack it:**
```bash
$ samdump2 SYSTEM SAM > hashes.txt
$ john --format=NT hashes.txt
```
+ `hashcat -m 1000 nt-hash.txt` is the GPU alternative.

## Options
+ *SYSTEM*   : the system hive file path (contains the boot key used to decrypt SAM).
+ *SAM*      : the SAM hive file path containing the account database.
+ *-d*       : enable debug output for decrypting hives.
+ *-o file*  : write the output to a file directly.

## Notes
+ On Kali: `apt install samdump2`; on Arch install via AUR (`yay -S samdump2`).
+ Covers legacy NT/2k/XP/Vista only — for Windows 7+ use `creddump`, chntpw, or `impacket-secretsdump -system SYSTEM -sam SAM LOCAL`.
+ Works offline — pull the hives from a disk, memory image, or live Linux boot.
+ Pairs with any offline-Mount technique: copy the hives to `/tmp` before working on a raw dd image.
+ On Vista+ the first hash is often blanked out (disabled accounts) — filter the lines before cracking.
