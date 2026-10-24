# Introduction
+ xfreerdp3 is the FreeRDP 3 RDP client — remote desktop connectivity from Linux, including drive redirects, running apps in sessions, and pass-the-hash.
+ Long, explicit flags make it easy to script connections; also supports audio, shared clipboard and /dynamic-resolution.
+ FreeRDP 3 brings the /pth flag — RDP authenticate directly with an NTLM hash (restricted admin style).

# Commands
1. **Basic RDP session with user / password:**
```bash
$ xfreerdp3 /u:user /p:'Passw0rd!' /v:192.168.1.10
```
+ add `/f` for fullscreen, or `/w:1280 /h:800` for a fixed window.

2. **Ignore self-signed certificates — always needed on pentest targets:**
```bash
$ xfreerdp3 /u:admin /p:'Passw0rd!' /v:192.168.1.10 /cert:ignore
```
+ `/cert:ignore` skips validation; keep aware this is only for trusted targets.

3. **Dynamic resolution — window resize adjusts the remote desktop in real time:**
```bash
$ xfreerdp3 /u:user /p:'Passw0rd!' /v:192.168.1.10 /dynamic-resolution
```

4. **Share a local folder as a drive (easy artifact exfil or payload drop):**
```bash
$ xfreerdp3 /u:user /p:'Passw0rd!' /v:192.168.1.10 /drive:/opt/share,share
```
+ shows inside the VM as `\\tsclient\share`.

5. **Pass-the-hash with NTLM (restricted admin must be enabled):**
```bash
$ xfreerdp3 /u:admin /pth:31d6cfe0d16ae931b73c59d7e0c089c0 /v:192.168.1.10 /cert:ignore
```

6. **Run a single RemoteApp instead of the whole desktop:**
```bash
$ xfreerdp3 /u:user /p:'Passw0rd!' /v:192.168.1.10 /app:program:calc.exe /clipboard
```
+ `/app:program:<exe>` launches just that program in a bordered window.

## Options
+ */u* / */p* / */v*           : username, password, server (port via `IP:port`).
+ */pth:*                      : authenticate with an NTLM hash (requires restricted admin or "allowed PT" registry).
+ */dynamic-resolution*        : window resizing tracks the remote screen.
+ */drive:/path,name*          : share a local folder as a remote drive.
+ */cert:ignore*               : skip certificate validation prompts.
+ */app:*                      : launch a specific RemoteApp instead of the desktop.
+ */f*                         : full-screen connection.

## Notes
+ On Kali: `apt install freerdp3-x11` (binary often still called `xfreerdp` or `xfreerdp3` depending on the version installed; try `apt-cache search freerdp`).
+ On Arch: `sudo pacman -S freerdp` — current version is FreeRDP 3.x and provides `xfreerdp`
(older `freerdp2` packages are also available for compatibility).
+ FreeRDP 2.x syntax is nearly identical — swap the binary name to `xfreerdp` for Kali's older packages.
+ For headless / scripted runs, add `+auto-reconnect`; `freerdp-shadow-cli` can expose an existing local desktop instead.
+ When RDP is on a nonstandard port, use `/v:192.168.1.10:3389`.
