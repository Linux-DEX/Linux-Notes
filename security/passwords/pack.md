# Introduction
+ PACK (Password Analysis and Cracking Kit) studies the structure of passwords in a corpus to optimise cracking.
+ `statsgen` profiles a password dump by length, charset, and simple mask.
+ `maskgen` turns those stats into an ordered list of hashcat masks; `policygen` tests/creates password policies; `rulegen` builds mutation rules.
+ It does not crack anything itself - it produces data for hashcat/john.

# Commands
1. **Profile a password dump:**
```bash
$ statsgen rockyou.txt
```
+ Prints length distributions, charset types, and the most common simple masks.

2. **Save statistics for later mask generation:**
```bash
$ statsgen rockyou.txt -o stats.py
```

3. **Generate optimised hashcat masks from the stats:**
```bash
$ maskgen stats.py --optmask -o best.hcmask
```
+ `--optmask` orders masks by expected coverage per cracking time.

4. **Sort masks by complexity/time target:**
```bash
$ maskgen stats.py --targettime 3600 --occurrence -o fast.hcmask
```
+ Keeps masks likely to finish within the target number of seconds.

5. **Generate or test a password policy by mask:**
```bash
$ policygen --masklen 8 --minlength 8 --charsetlower 1 --charsetdigit 1
```
+ Useful to model the policy an organisation enforces (e.g. 8+ chars, letters and digits).

6. **Use a generated mask with hashcat:**
```bash
$ hashcat -a 3 -m 0 hash.txt best.hcmask
```
+ `-a 3` is hashcat's mask attack mode.

## Options
+ *-o <file>*            : Write output to a file (all sub-tools).
+ *--optmask*            : Optimise mask list ordering in maskgen.
+ *--targettime <sec>*   : Aim masks to finish within this time budget.
+ *--masklen <n>*        : Length of the mask considered by policygen.
+ *--minlength <n>*      : Minimum length accepted by the policy.
+ *--charsetlower/upper/digit/special* : Charset composition flags for policygen.

## Notes
+ On Kali: `apt install pack` (Kali repo).
+ On Arch: `yay -S pack` (install via AUR).
+ Use a breach corpus you are legally allowed to analyse for training.
+ Masks generated from real dumps hit users who share the same habits.
+ Pipe output straight into `hashcat -a 3` or `john` for structured guessing.
