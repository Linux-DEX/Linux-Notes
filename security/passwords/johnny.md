# Introduction
+ johnny is a GTK graphical front-end for John the Ripper.
+ It simplifies loading hashes, picking attack modes, and viewing cracked passwords in a window.
+ It requires John the Ripper (jtr/john) to be installed and usually works with the community jumbo build.

# Commands
1. **Just start the GUI:**
```bash
$ johnny
```
+ It opens a window with tabs to load a password file and configure attacks.

2. **Point johnny at a shadow/hash file (typical flow):**
```bash
$ sudo unshadow /etc/passwd /etc/shadow > hashes.txt
$ johnny
```
+ Then click "Open password file..." inside johnny and pick `hashes.txt`.

3. **Check the john binary johnny uses:**
```bash
$ johnny --help
```
+ Johnny mostly depends on john settings; `--help` exposes a few tool-path hints.

## Notes
+ On Kali: `apt install johnny` (Kali repo; install `john` too if missing).
+ On Arch: `yay -S johnny` (install via AUR).
+ For headless or scripted work plain `john` is faster and more capable than the GUI.
+ All results are stored in the same `~/.john/john.pot` pot file as john itself.
+ Requires a running X/Wayland display; no good over a bare SSH session.
