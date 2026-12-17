# Introduction

+ arsenal-ng is a terminal cheat-sheet launcher for penetration testing tools. It is written in Go.
+ It is a rewrite of the older `arsenal` tool. It has more than 250 tools and about 3000 commands.
+ The interface is a text UI. You type to search, pick a command, fill the `{{placeholders}}`, and press Enter.
+ The selected command is written to the terminal input buffer. You can edit it before you run it.
+ You can set global variables, for example `target` or `lhost`, and the values fill into every command.
+ It is a note and launcher tool. It does not run a scan by itself.

# How it works

```
 arsenal-ng
   |
   v
 search  ->  pick a command  ->  fill {{args}}  ->  command goes to the shell prompt  ->  you press Enter
```

+ On Linux, the terminal prefill uses the TIOCSTI ioctl. Newer kernels disable TIOCSTI by default. See the Notes section.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install arsenal-ng
```

2. **Install with Go:**
```bash
$ go install -v github.com/halilkirazkaya/arsenal-ng/cmd/arsenal-ng@latest
```
+ This needs Go 1.26 or later. Make sure `$(go env GOPATH)/bin` is in your `PATH`.

3. **Start the text UI:**
```bash
$ arsenal-ng
```
+ Type to search. Use the arrow keys to move. Press `Enter` to select a command.

4. **Optional short alias:**
```bash
$ echo "alias a='arsenal-ng'" >> ~/.bashrc
$ source ~/.bashrc
```

## Keys

+ `Up` / `Down` — move in the list.
+ `Enter` — select the command and fill it into the terminal input.
+ `set key=value` — set a global variable.
+ `unset key` — remove a global variable.
+ `variables` — show the global variables.
+ `tools` — list the bundled tools and the command count.
+ `help` — show the key help. `?` also opens help.
+ `Esc` — quit.
+ The bottom bar shows context actions while you type.

## Options

+ arsenal-ng has no server or scan options. It starts the text UI with no arguments.
+ Shell variables in a command use the form `{{arg}}` or `{{arg|default}}`.
+ `batch` and `loop` are not arsenal-ng keywords. They are separate tools (for example `msfpc`).

## Notes

+ Kali: `sudo apt install arsenal-ng`.
+ Arch: use the AUR, or `go install` from the upstream repository.
+ Linux and macOS are supported. On Windows, use WSL only.
+ If the terminal prefill does not work on Linux kernel 6.2 or later, you have two choices:
  - Allow TIOCSTI for the current session: `sudo sysctl -w dev.tty.legacy_tiocsti=1`. The setting is lost at reboot.
  - Give the binary the `CAP_SYS_ADMIN` capability: `sudo setcap "cap_sys_admin+ep" $(which arsenal-ng)`. This capability is almost equal to root. Use it only if you accept the risk.
+ The command library is data, not advice. Check a command before you run it, especially the delete and write options.
