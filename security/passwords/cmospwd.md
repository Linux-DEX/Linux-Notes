# Introduction
+ CMospwd recovers BIOS passwords stored in the CMOS memory of a running system.
+ It reads the CMOS via direct I/O and tries several known manufacturer encodings to decode the stored password.
+ Usually run from a bootable environment because a running OS cannot easily access raw CMOS ports.

# Commands
1. **Probe and print recoverable BIOS passwords:**
```bash
$ cmospwd
```
+ Without arguments it scans, checks common encryptions, and prints matches.

2. **Force a specific BIOS vendor decode:**
```bash
$ cmospwd ACER
```
+ Names like ACER, AMI, AWARD, DELL, HP restrict the decoding logic used.

3. **Dump the raw CMOS bytes for manual analysis:**
```bash
$ cmospwd /usr/bin/xxd
```
+ Some builds allow piping the dump into another tool for custom decoding.

4. **Run it from a boot CD/USB where the tool ships:**
```bash
$ boot from CmosPwd CD, then run cmospwd from the shell
```
+ Many rescue/forensic live CDs include cmospwd.

## Notes
+ On Kali: `apt install cmospwd` (Kali repo; often described as needing a live environment).
+ On Arch: `yay -S cmospwd` (install via AUR).
+ Not always reliable - newer UEFI firmware rarely stores passwords in plain CMOS.
+ Only run against hardware you own or are authorised to test.
+ For modern systems, look at vendor-specific service or recovery paths instead.
