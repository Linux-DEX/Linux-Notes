# Introduction
+ RegRipper is a collection of Perl "plugins" that pull specific forensic data out of Windows registry hives.
+ Each plugin prints named facts: autoruns, USB history, user profile paths, typed URLs, recently used apps, and much more.
+ Profiles (like NT, SYSTEM, NTUSER) bundle plugins matched to a hive type, and the rip.pl launcher drives them.
+ Kali ships it with the plugin set preinstalled.

# Commands
1. **Run the NT profile against a full hive set:**
```bash
$ rip.pl -f NT
```
+ This expects hive files in the current directory or configured paths; check the profile's .rr file for details.

2. **Run all plugins for one hive:**
```bash
$ rip.pl -r SYSTEM -f all
```
+ Windows users run the same thing with `rip.exe -r SYSTEM -f ALL`.

3. **Run a single plugin against one hive:**
```bash
$ rip.pl -r NTUSER.DAT -p usbstor
```
+ -p targets one plugin by name; most plugins print a humanized report with timestamps preserved.

## Options
+ *-r <hive>*   : path to the registry hive file
+ *-f <profile>* : run a full profile of plugins (NT, SYSTEM, SAM, all...)
+ *-p <plugin>* : run a single plugin
+ *-c*          : CSV instead of the default report format

## Notes
+ On Kali: `apt install regripper`.
+ On Arch: install via AUR (`yay -S regripper-git`).
+ Kali keeps profiles in /usr/share/regripper; copy your hive files there or run rip.pl from that directory.
+ Combine with reglookup.md in this folder when a plugin misses the value you want.
