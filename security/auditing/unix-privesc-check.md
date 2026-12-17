# Introduction

+ `unix-privesc-check` is a shell script that checks Unix systems for simple privilege escalation vectors.
+ It is one file. Copy it to the target and run it. There is no compile step and no install step on the target.
+ It looks for permission problems and settings that can let a local user escalate to another user or read local application data (for example databases).
+ It can run as a normal user or as root. Root can read more files, so the report is better.
+ The output is long text. Search for the word `WARNING`. Each warning is a candidate to check by hand.
+ The script is old (version 1.6). Some checks do not apply to current systems. Use it as a checklist, not as the final word.
+ Use it only on systems that you own, or that you have written permission to test.

# How it works

```
 unix-privesc-check standard | detailed
   |
   +--> prints hostname, uname, interfaces, users, mount points, ...
   +--> checks file permissions, scripts, cron jobs, services, libraries, ...
   |
   v
 text report with sections and WARNING lines  --->  review each warning by hand
```

+ `standard` mode is a speed-optimized check of many common settings.
+ `detailed` mode also checks the permissions of open file handles and called files (for example files parsed from shell scripts and linked `.so` files). It is slow and has more false positives.
+ The script prints a banner at the start. The banner includes the license and the permission notice.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install unix-privesc-check
```

2. **Show the help:**
```bash
$ unix-privesc-check -h
```

3. **Run the standard check:**
```bash
$ unix-privesc-check standard
```

4. **Run the detailed check:**
```bash
$ unix-privesc-check detailed
```

5. **Save the report and find the warnings:**
```bash
$ unix-privesc-check standard > /tmp/upc.txt 2>&1
$ grep -n WARNING /tmp/upc.txt
```
+ Run the detailed mode the same way:
```bash
$ unix-privesc-check detailed > /tmp/upc-detailed.txt 2>&1
```

6. **Copy the script to a target and run it there:**
```bash
$ scp /usr/bin/unix-privesc-check user@target:/tmp/
$ ssh user@target 'sh /tmp/unix-privesc-check standard > /tmp/upc.txt 2>&1; grep WARNING /tmp/upc.txt'
```

7. **Run as root for a fuller report:**
```bash
$ sudo /usr/bin/unix-privesc-check standard > /tmp/upc-root.txt 2>&1
```

## Options

+ `standard` — fast check of common security settings.
+ `detailed` — standard checks plus open file handles and called files. Slow, with more false positives.
+ There are no other command options. Run the script with no argument or `-h` to see the usage line.

## Notes

+ Kali: `sudo apt install unix-privesc-check`. The script is also at `/usr/bin/unix-privesc-check`.
+ Arch: use the AUR, or download the script from `pentestmonkey.net/tools/unix-privesc-check` or the upstream repository.
+ The report includes the hostname, kernel, IP addresses, user list, and file paths. Store it as sensitive data.
+ The `standard` run is quick. The `detailed` run can take a long time on a large filesystem. Use a timeout and run it on a copy if possible.
+ The script is from the era of older Linux, Solaris, HP-UX, and FreeBSD systems. Some commands may not exist or may print errors on a current distribution. Errors are normal; read the warnings.
+ A warning is not a confirmed vulnerability. Check the file owner, the permission, and whether your user can really write or read the target.
+ For a modern automated check, see `peass-ng.md` in this folder. Use both and compare the results.
