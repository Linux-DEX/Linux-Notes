# Introduction
+ sucrack is a local privilege-testing tool that drives `su` with a wordlist of password candidates.
+ It spawns child shells to guess passwords for another user without disabling su's rate limits too quickly.
+ Limited practical use today - most systems lock accounts or log excessive su attempts.

# Commands
1. **Crack the root password with a wordlist:**
```bash
$ sucrack -w list.txt
```
+ Defaults to guessing passwords for the root account.

2. **Target a specific user:**
```bash
$ sucrack -w list.txt -u alice
```

3. **Tune the delay between attempts:**
```bash
$ sucrack -w list.txt -s 3
```
+ `-s` sets seconds to sleep between su invocations to avoid tripping locks.

4. **Auto-restart su with more workers:**
```bash
$ sucrack -w list.txt -a 2
```
+ `-a <n>` lets sucrack restart su after failures with n parallel workers.

5. **Change the shell/worker prompts used during cracking:**
```bash
$ sucrack -w list.txt -s 1 -a 4 -u alice
```

## Options
+ *-w <file>*   : Wordlist of candidate passwords.
+ *-u <user>*   : Target user (default root).
+ *-a <n>*      : Auto-restart su with n background workers.
+ *-s <secs>*   : Sleep between su attempts.
+ *-c <chars>*  : Prompt character to detect success (rarely changed).
+ *--help*      : Full option summary.

## Notes
+ On Kali: `apt install sucrack` (Kali repo).
+ On Arch: `yay -S sucrack` (install via AUR).
+ Deployed far less today - PAM limits, faillock, and logging make su brute force noisy.
+ Consider `john`/`hashcat` against `/etc/shadow` instead when you have that file.
+ Only use where you have authorisation (your own lab or pentest engagement).
