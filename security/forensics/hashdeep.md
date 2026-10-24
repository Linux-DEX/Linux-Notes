# Introduction
+ hashdeep computes hashes for many files at once and writes an "audit" listing that can be re-checked later.
+ It is from the md5deep suite and supports md5, sha1, sha256, sha512 and whirlpool in one pass.
+ Classic forensic use: baseline a system, then re-audit and diff to find changed, added or missing files.
+ Its output has a stable header plus per-file lines, so runs can be diffed and scripted.

# Commands
1. **Baseline the whole root filesystem:**
```bash
$ sudo hashdeep -r / > /root/baseline.txt
```
+ -r walks directories recursively; keep the baseline somewhere read-only.

2. **Audit a data directory against the baseline:**
```bash
$ sudo hashdeep -r -k /root/baseline.txt -X /data
```
+ -k loads the baseline and enables audit mode; -X prints only files that do not match the known list.

3. **Show only files that still match the baseline:**
```bash
$ sudo hashdeep -r -k /root/baseline.txt -M -w /data
```
+ -M lists matching files; -w additionally warns about files not present in the baseline at all.

4. **Hash a single file with specific algorithms:**
```bash
$ hashdeep -c md5,sha256 /etc/passwd
```

## Options
+ *-r*          : recurse directories
+ *-c <algs>*   : hash algorithms, comma separated
+ *-k <file>*   : load the known/baseline file and switch on audit mode
+ *-X* / *-x*   : show only mismatches (full / terse output)
+ *-M* / *-m*   : show only matches (full / terse output)
+ *-w*          : warn about files missing from the baseline

## Notes
+ On Kali: `apt install hashdeep`.
+ On Arch: `sudo pacman -S hashdeep`.
+ Store baselines offline (USB or read-only share) so an attacker cannot quietly regenerate them.
+ ssdeep.md in this folder gives fuzzy matches when files were slightly modified instead of exactly hashed.
+ For continuous integrity monitoring, see security/auditing/aide.md in this repo.
