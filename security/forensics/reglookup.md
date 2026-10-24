# Introduction
+ reglookup reads Windows NT registry hives (NTUSER.DAT, SOFTWARE, SYSTEM...) and prints every key and value as rows.
+ Output is tab-separated, with key paths (including subkeys), value types and data, and per-key timestamps.
+ It does not write to the hive: a parse-only tool made for forensic runs.
+ A second binary, reglookup-recover, enumerates deleted keys/values still present in the file.

# Commands
1. **Dump the SYSTEM hive to a file:**
```bash
$ sudo reglookup SYSTEM > reg.txt
```

2. **List subkeys only (no values):**
```bash
$ reglookup -i SYSTEM
```
+ Keys-only output maps the hive structure quickly.

3. **Filter with a path prefix:**
```bash
$ reglookup -p 'ControlSet001\Services' SYSTEM
```
+ -p cuts billions of rows down to the services list you care about.

## Options
+ *-i*         : list subkeys only
+ *-p <prefix>* : only keys and values under this key-path prefix

## Notes
+ On Kali: `apt install reglookup`.
+ On Arch: install via AUR (`yay -S reglookup`).
+ For interpretation (persistence, USB history), use regripper.md in this folder; reglookup just lists facts.
+ reglookup-recover parses the key/values marked free/deleted — always try it when a hive looks wiped.
