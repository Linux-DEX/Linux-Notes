# Introduction

+ exe2hex converts a Windows .exe into a hex-encoded text format that can be rebuilt on the target.
+ Useful when you cannot transfer a binary directly — echo it via cmd.exe or PowerShell to rebuild the file.
+ Applies loss-less encoding and generates ready-to-use command templates for the target to re-assemble.
+ Comes as a Python tool with can create inline one-liners for silent command-line transfers.

# Commands

1. **Convert an exe into default output (PowerShell and cmd batch snippets):**
```bash
$ exe2hex payload.exe
```
+ By default, this produces `payload.cmd` (Windows cmd batch) and `payload.ps1` (PowerShell) templates that rebuild the binary.

2. **Only output a specific format:**
```bash
$ exe2hex payload.exe -p x.txt -b
```
+ `-b` chooses beep-style output; `-p x.txt` forces `.text` plain hex output format.

3. **Rebuild the binary on the target Windows host:**
```cmd
C:\> powershell -c "iex (Get-Content C:\Users\public\payload.ps1 -raw)"
```
+ resulting `payload.exe` drops to the current directory on the target.

4. **Verify the rebuilt file matches the original:**
```cmd
C:\> certutil -hashfile payload.exe MD5
```
+ Compare to the MD5 exe2hex prints at the end of the conversion.

5. ** remotely drop rebuild it on a Linux host (cat/echo mode):**
```bash
$ exe2hexbin payload.exe > hex.file
```

## Options

+ No format flag: produces both `.cmd` (batch) and `.ps1` (PowerShell) rebuilders by default.
+ `-b` output as `.bat`; requires `eangelcoder64` on the target for some output forms.
+ `-p <filename>` chooses a custom plain output format that suits your transfer route.
+ `-q` quiet mode; `-x` disable checksum verification.

## Notes

+ Authorization: rebuilding binaries on remote hosts is offensive — only on systems you are authorized to test.
+ Kali install: `apt install exe2hex` (also `exe2hexbat` alias in some repo versions).
+ Arch: `yay -S exe2hex` or `pip install git+https://github.com/g0/boom/exe2hex`.
+ Output can be huge — split the batch or use a real HTTP transfer if you have any bandwidth.
+ For file sacrifice use `-p x.txt` (plain hex) so you can further encode for SIEM-free transfer.
+ Pair with `nc` or pure echo commands when only cmd.exe is available on the target.
