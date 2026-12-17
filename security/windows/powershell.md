# Introduction

+ PowerShell is a cross-platform shell, scripting language, and configuration tool from Microsoft. It is built on .NET.
+ On Windows, `powershell.exe` is included. On Linux and macOS, the command is `pwsh`.
+ PowerShell sends objects between commands, not only text. You can filter, sort, and format the result of one command in the next.
+ In security work, PowerShell is used to run and test many tools: `PowerView.ps1`, `SharpHound.ps1`, `Invoke-Mimikatz`, and other scripts in `powersploit.md` and `nishang.md`.
+ It also runs on Kali. This lets you test Windows scripts and encoded commands from your Linux host.
+ Run PowerShell commands only on systems that you own, or that you have written permission to test.

# How it works

```
 pwsh (Linux/macOS/Kali) or powershell.exe (Windows)
   |
   +-- interactive prompt
   +-- -File script.ps1      runs a script file
   +-- -Command "..."        runs a command or block and exits
   +-- -EncodedCommand ...   runs a Base64 UTF-16LE command (no quotes needed)
   |
   v
 .NET objects  ---> pipeline (|)  ---> filter / select / format / export
```

+ A cmdlet has the form `Verb-Noun`, for example `Get-ChildItem` or `Get-Content`.
+ The pipeline passes objects. `Where-Object` and `Select-Object` work on the objects, not on the printed text.
+ The execution policy is a startup safety setting. It is not a security boundary. On Linux, the execution policy does not apply.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install powershell
```
+ The package provides `pwsh`.

2. **Start an interactive shell:**
```bash
$ pwsh
```

3. **Run one command and exit:**
```bash
$ pwsh -NoProfile -Command "Get-Date"
$ pwsh -NoProfile -Command "Get-ChildItem /tmp | Select-Object Name, Length"
```

4. **Run a script file:**
```bash
$ pwsh -NoProfile -File ./check.ps1
```

5. **Read commands from standard input:**
```bash
$ echo 'Get-Process | Select-Object -First 5' | pwsh -NoProfile -Command -
```

6. **Run a Base64-encoded command:**
```bash
$ pwsh -NoProfile -EncodedCommand RwBlAHQALQBEAGEAdABlAA==
```
+ To make an encoded command, encode the text as UTF-16LE and then Base64:
```powershell
PS> $c = 'Get-Date'
PS> [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($c))
```
+ Encoding hides the text from a quick look in a command line. It is not encryption. Logs and alerts can decode it.

7. **Use a different working directory:**
```bash
$ pwsh -WorkingDirectory /tmp
```

8. **Get structured output for scripts:**
```bash
$ pwsh -NoProfile -Command "Get-Process | Select-Object -First 3" -OutputFormat xml
```
+ `-OutputFormat` accepts `Text` or `XML`.

9. **On Windows, bypass the execution policy for one process:**
```powershell
PS> pwsh -ExecutionPolicy Bypass -File .\script.ps1
```
+ This applies only to the current process. It does not change the machine policy.

10. **Use basic cmdlets:**
```powershell
PS> Get-ChildItem
PS> Get-Content file.txt
PS> Get-Process
PS> Get-Help Get-ChildItem
PS> Get-Command *service*
```

## Options

+ `-File <path>` — run a script file. The file must be the last parameter that takes no value.
+ `-Command "<text>"` — run the command text and exit, unless `-NoExit` is also given.
+ `-EncodedCommand <base64>` — run a Base64 string that holds a UTF-16 command.
+ `-NoProfile` — do not load the profile scripts. Use it for repeatable runs.
+ `-NoLogo` — hide the banner.
+ `-NoExit` — stay in the shell after the startup commands.
+ `-NonInteractive` — fail instead of asking for input. Use it in scripts and CI jobs.
+ `-ExecutionPolicy <policy>` — set the session policy. It applies only on Windows.
+ `-OutputFormat <Text|XML>` — output format for the process.
+ `-InputFormat <Text|XML>` — input format for the process.
+ `-WorkingDirectory <path>` — set the starting folder.
+ `-Login` — on Linux and macOS, start as a login shell.
+ `-Version` — print the version.
+ `-SSHServerMode` — used by `sshd_config` as an SSH subsystem. Do not use it directly.
+ `-h`, `-Help`, `-?` — show the help.

## Notes

+ Kali: `sudo apt install powershell`. The package is `powershell` and the binary is `pwsh`.
+ Arch: use the AUR, or the official Microsoft package repository.
+ Windows: `powershell.exe` is Windows PowerShell 5.1. `pwsh` is PowerShell 7. Both can run on the same host. Some old scripts need Windows PowerShell.
+ `-NoProfile` is important for testing. A user profile can set aliases, variables, and proxies that change the result.
+ `-ExecutionPolicy` is not a security control. Any user can start `powershell.exe` with `-ExecutionPolicy Bypass` or `-EncodedCommand`.
+ PowerShell logs can record script blocks and command lines. Check the Windows event logs and the Script Block Logging policy when you test detection.
+ PowerShell scripts are plain text. Review a downloaded script before you run it. See `powersploit.md`, `nishang.md`, and `powershell-empire.md` for security scripts.
