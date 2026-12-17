# Introduction

+ PEASS-ng is the Privilege Escalation Awesome Scripts SUITE (new generation).
+ It contains two main tools:
  - `linpeas` — a Linux, macOS, and Unix script that looks for local privilege escalation paths.
  - `winpeas` — Windows scripts and binaries that look for local privilege escalation paths.
+ The tools check file permissions, SUID and SGID files, capabilities, services, scheduled jobs, sudo rights, credentials, and common misconfigurations.
+ The output uses colors: red and yellow mark items to check by hand. They are not confirmed exploits.
+ The suite is noisy. It reads many files and runs many commands. On a monitored host, the administrator can see it.
+ Use it only on systems that you own, or that you have written permission to test.

# How it works

```
 Target host
   |
   +--> linpeas (Linux)  ---> checks sudo, SUID, capabilities, cron, services, files, env, ...
   +--> winpeas (Windows)--> checks services, permissions, registry, autologon, credentials, ...
   |
   v
 colored text output  --->  review each red/yellow line  --->  confirm the path by hand
```

+ The tools are checklists with colors. They do not exploit anything.
+ LinPEAS runs as a shell script or as a compiled binary for Linux and macOS (x86, x86-64, ARM).
+ WinPEAS runs as a `.exe`, a `.bat`, or a `.ps1` file. It has 32-bit, 64-bit, and `.ofs` (obfuscated) builds.
+ On Kali, the package stores the files under `/usr/share/peass/`. The commands `linpeas`, `winpeas`, and `peass` show the file list.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install peass
```
+ The package installs the tools under `/usr/share/peass/linpeas/` and `/usr/share/peass/winpeas/`.

2. **Show where the files are:**
```bash
$ linpeas -h
$ winpeas -h
$ peass -h
```

3. **Run LinPEAS on the target:**
```bash
$ bash /usr/share/peass/linpeas/linpeas.sh
```
+ Copy the script to the target, or run it from your own path if the target shares the filesystem.

4. **Run all LinPEAS checks:**
```bash
$ ./linpeas.sh -a
```
+ `-a` enables all checks. It is slower and louder than the default.

5. **Save the LinPEAS output:**
```bash
$ ./linpeas.sh | tee /tmp/linpeas.out
```

6. **Run WinPEAS on a Windows target:**
```bat
C:\Temp\winPEASx64.exe
```
+ Use `winPEASany.exe` when you are not sure of the architecture. `winPEAS.bat` and `winPEAS.ps1` are the script versions.

7. **Run WinPEAS from PowerShell:**
```powershell
PS> .\winPEAS.ps1
```

8. **Turn the output into a report:**
+ The upstream project has a `parsers/` folder. The parsers convert PEASS output to JSON, HTML, or PDF.

## Options

+ `linpeas.sh -h` — show the script options.
+ `linpeas.sh -a` — run all checks.
+ On Kali, `linpeas` and `winpeas` are small wrappers that list the bundled files. Run the file you need.
+ `winPEASx64.exe` — 64-bit Windows build.
+ `winPEASx86.exe` — 32-bit Windows build.
+ `winPEASany.exe` — build for either architecture.
+ `winPEAS.bat` / `winPEAS.ps1` — script versions for restricted hosts.

## Notes

+ Kali: `sudo apt install peass`. The upstream project is `github.com/peass-ng/PEASS-ng`.
+ Arch: use the AUR, or download the latest release from GitHub.
+ Read the whole output. Do not stop at the first red line. The useful findings are often in the yellow and white lines: writable service paths, old libraries, and saved credentials.
+ Run both tools as a normal user first. Then compare the result with a run as root or Administrator to see what extra access gives you.
+ WinPEAS can need Administrator rights for some checks. Without them, it skips part of the service and process checks.
+ The output often contains hostnames, user names, passwords, and tokens. Store the output as sensitive data.
+ For manual Linux escalation checks, see `unix-privesc-check.md` in this folder. For Windows AD paths, see `bloodhound.md` and `bloodyad.md`.
