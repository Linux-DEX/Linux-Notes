# Introduction
+ xspy is an ancient X11 keylogger: it connects to an X server and records raw keystrokes (keyvalue events) as they happen.
+ Real xspy watches XTest/keyboard "keyvalue" events — an X11 session on an old X server that allows it is all it takes.
+ The technique (invalid today on modern X security) reads "keyvalue" changes globally rather from a focused window, plus can also record active window title changes (window-focus history).
+ Short note era-tool, but important historical lesson: where X security dies, credential spying begins.

# Commands
1. **Log keystrokes of the local X display:**
```bash
$ xspy -display :0
```
+ Prints each keypress as a character to stdout — run from your own authorized display or demo box.

2. **Stream inside an SSH-forwarded display on a remote host that trusts you:**
```bash
$ xspy -display 192.168.0.5:0
```
+ Requires the remote X server to have `xhost +192.168.0.99` (or equivalent) granting your host connection — the core old-X misconfiguration.

3. **Test whether X authority lets you connect at all first (xspy is loud otherwise):**
```bash
$ xdpyinfo -display 192.168.0.5:0 | head -5
```
+ If info flows, xspy likely works. If not, keylogger attempt is dead on arrival.

4. **Log the output to a file for a lab demo:**
```bash
$ xspy -display :0 | tee log.txt
```

5. **Harden X against this in a defense demo (lock the server back down):**
```bash
$ xhost -
```
+ Remove unauthenticated X access (`xhost +` is the misconfiguration that makes xspy possible at all).

## Options
+ `-display D` — X display: `:0` for the local socket, `host:display` for a remote X server.
+ Output is plain printed text (one key press per character, with escape sequences for names like `<Space>`).

## Notes
+ Install on Kali: `apt install xspy` (in kali-tools-sniffing-* groups; the binary sits in /usr/bin/xspy).
+ Arch: not packaged — it's a tiny source snippet from classic tool collections; compile it yourself or skip it.
+ Reality check: modern Xorg with access control, Xwayland and **Wayland sessions** make xspy useless — desktops running Wayland stop it cold.
+ Exploit-relevance today: demo-era tool; wayland+pam or real keylogger frameworks (e.g. on compromised sessions) is the modern analogue.
+ Historic GLOSSARY: pairs conceptually with X11 MITM tools like `xwatchwin`, `xfreeze`, `xagent` — all died off the moment X auth caught up.
