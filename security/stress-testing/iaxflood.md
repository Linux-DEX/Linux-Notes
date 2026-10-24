# Introduction

+ iaxflood is a small flood tool that saturates Asterisk IAX (IAX2) call traffic over UDP 4569.
+ Sends garbage / forged IAX frames to overload an Asterisk server or VoIP gateway.
+ Short-note utility from the VoIP stress suite (Commda family) — often used with inviteflood.

# Commands

1. **Flood with the positional-arg syntax:**
```bash
$ sudo iaxflood 192.168.1.5 192.168.1.10 eth0 passwd123
```
+ Roughly: source IP, target IP, interface, and IAX password (your build's `iaxflood -h` confirms the order).

2. **Show help / usage:**
```bash
$ iaxflood -h
```

3. **Target a specific port:**
```bash
$ sudo iaxflood 192.168.1.5 192.168.1.10:4569 eth0 passwd123
```

## Options

+ `src` — source (spoofed) IP.
+ `dst` — target IP/host.
+ `interface` — local capture/inject interface.
+ `password` — IAX password (needed to craft valid frames).
+ `-h` — show usage.

## Notes

+ Useful only against IAX-speaking Asterisk systems with UDP 4569 reachable.
+ Requires a valid-ish IAX frame structure — some builds need the shared password.
+ On Kali: `apt install iaxflood`.
+ On Arch: `yay -S iaxflood` (AUR).
+ Modern VoIP deployments have mostly replaced IAX with SIP — still relevant on legacy Asterisk boxes.
+ Lab use only; IAX floods will take a PBX offline quickly.
