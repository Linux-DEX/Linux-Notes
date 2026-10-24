# Introduction
+ hashid identifies the likely hash type of a given string.
+ It supports hundreds of hash types including MD5, SHA family, bcrypt, and database hashes.
+ It can print the equivalent hashcat mode numbers and john-the-ripper format names.
+ Accepts a hash on the command line or a file containing many hashes.

# Commands
1. **Identify a single hash:**
```bash
$ hashid '5f4dcc3b5aa765d61d8327deb882cf99'
```
+ Quote the hash so shell metacharacters are not interpreted.

2. **Show hashcat mode numbers:**
```bash
$ hashid -m '5f4dcc3b5aa765d61d8327deb882cf99'
```

3. **Show john format names as well:**
```bash
$ hashid -m -j '5f4dcc3b5aa765d61d8327deb882cf99'
```
+ `-m` adds hashcat modes, `-j` adds john formats.

4. **Identify every hash in a file:**
```bash
$ hashid -m -j hash.txt
```
+ Each line is treated as a separate hash candidate.

5. **Recipe-style output for use in scripts:**
```bash
$ grep -oE '[a-f0-9]{32}' dump.txt | head -1 | xargs -I{} hashid -m {}
```

## Options
+ *-m*          : Show hashcat mode numbers alongside each guess.
+ *-j*          : Show john-the-ripper format names.
+ *-f*          : Read hashes from a file instead of the argument.
+ *-e*          : Show example hashes for each candidate format.
+ *--help*      : List all supported hash categories.

## Notes
+ On Kali: `apt install hashid`.
+ On Arch: `pacman -S hashid` (in community/extra repos).
+ Pairs well with `hashcat -m <mode>` and `john --format=<format>`.
+ Ambiguous strings can match many formats - shortlist the plausible ones by length.
+ For the older interactive tool see `hash-identifier`.
