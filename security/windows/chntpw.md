# Introduction
+ chntpw is an offline Windows password utility — resets local account passwords and clears flags by editing the registry hives directly.
+ Works on a mounted NTFS disk (from a Linux live boot / Kali live USB) — no need to boot Windows to gain admin.
+ Also opens software, system, and user profiles hives; useful for extracting Winlogon / autologon data.

# Commands
1. **Mount the Windows partition and inspect the SAM hive:**
```bash
$ mount -t ntfs-3g /dev/sda1 /mnt
$ chntpw -l /mnt/WINNT/System32/config/SAM
```
+ `-l` lists every local user in the database.

2. **Edit a specific user interactively (clear their password):**
```bash
$ chntpw -u Administrator /mnt/WINNT/System32/config/SAM
```
+ interactive menu option 1 = clear (blank) the password, 2 = unlock, 4 = promote to administrator, q = quit (yes to save).

3. **Reset by editing SYSTEM sam in one step:**
```bash
$ chntpw -i /mnt/WINNT/System32/config/SAM /mnt/WINNT/System32/config/SYSTEM
```
+ `-i` interactive menu — walks through user selection and registry hive editing.

4. **Just check hives / list users without resetting:**
```bash
$ chntpw -L /mnt/WINNT/System32/config/SAM
```

## Options
+ *-l / -L* : list users in the SAM hive (l = detail, L = short list).
+ *-u user* : pick the user to operate on directly.
+ *-i*      : fully interactive registry + user editor.
+ *-e*      : raw registry editor mode (like a hex-ish regedit console).
+ *-w*      : write hive changes immediately instead of a temp file.

## Notes
+ On Kali: `apt install chntpw`; on Arch install via AUR (`yay -S chntpw`).
+ Hives live under `Windows/System32/config/` on modern Windows (`WINNT/...` on older installs — use whichever exists).
+ Clearing a password is cleaner than resetting it: a "reset" breaks EFS / DPAPI tied to the old password while a blank works.
+ Great for CTF / lab boxes where you have physical access but no credentials.
+ Domain accounts cannot be reset this way — chntpw handles only the local SAM database.
