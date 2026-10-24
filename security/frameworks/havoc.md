# Introduction

+ Havoc is a flexible, modern open-source post-exploitation command-and-control framework.
+ Comparable in concept to Cobalt Strike; a Demon agent beacons back over HTTP(S), SMB, or other transports.
+ Built with a team server, an operator-rich GUI client, and support for custom agents and payloads.
+ Supports sleep obfuscation, indirect syscalls, and evasion options during payload generation.

# Commands

1. **Install dependencies and build the team server on the C2 host:**
```bash
$ sudo apt install build-essential libgcrypt-dev qt-base-multimedia qt5multimedia
$ git clone https://github.com/HavocFramework/Havoc.git
$ cd Havoc/teamserver && go build main.go
```

2. **Generate a default team server profile:**
```bash
$ ./teamserver server --profile ./teamserver/profiles/havoc.yaotl
```

3. **Start the team server (alias on some Kali packages):**
```bash
$ sudo havoc-server -p 443 -P MyPassword
```

4. **Connect from the Havoc client GUI:**
```bash
$ sudo havoc-client
```
+ Connect to 127.0.0.1 (or team IP) on port 40056 (default) with your operator password.

5. **Generate a payload in the GUI:**
+ Payloads tab > Generate: choose Demon agent, transport HTTP/HTTPS, listening address/port, and click Generate to produce a `.exe`/shellcode blob for distribution.

6. **Interact with a Demon agent:**
+ In the session chat: run `Task List`, `shell whoami`, or `Shellcode Execute` from right-click menu.

## Options

+ `--profile` selects an alternate JSON profile for team server settings (listeners, agent options).
+ `-p` sets the dashboard/team server connection port; `-P` sets the operator password.
+ Listener types in GUI: HTTP/Hypertext (with SNI + domain fronting), SMB, and custom transports.
+ Agent options: kill date, working hours, sleep jitter, evasion/indirect syscalls.

## Notes

+ Authorization: use Havoc only against systems you own or have documented authorization to test.
+ Kali install: `apt install havoc` (may require enabling the kali-rolling or full repo).
+ Arch: `yay -S havoc` (AUR) or build the team server and client from source with Go and Qt.
+ Payload architecture must match the target (x64 Demon for a 64-bit Windows box).
+ The team server and client use mTLS; check the log on connection failures.
+ Keep the profile in version control to standardize your team's C2 setup.
