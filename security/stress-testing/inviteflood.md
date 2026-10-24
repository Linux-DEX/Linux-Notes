# Introduction

+ inviteflood floods a target SIP entity with SIP INVITE messages over UDP.
+ Triggered from a network interface; takes a target extension/URI and hammers it with unsolicited call setups.
+ Classic tool for testing how a PBX, softswitch, or SIP proxy handles call-setup storms.
+ PART of the Kali legacy VoIP stress toolkit; pairs with rtpflood and sipsak for wider coverage.

# Commands

1. **Flood INVITEs at a target SIP address:**
```bash
$ sudo inviteflood eth0 100 192.168.1.10 192.168.1.10 5060
```

2. **Flood with a full SIP URI target:**
```bash
$ sudo inviteflood eth0 target sip:target@192.168.1.10
```
+ Older positional forms differ: check `inviteflood -h` for your build's arg order.

3. **Flood a specific extension range with a rate limit:**
```bash
$ sudo inviteflood eth0 100-199 192.168.1.10 192.168.1.10 5060 -l 10000
```

4. **Show help / usage:**
```bash
$ inviteflood -h
```

## Options

+ `<interface>` — interface to send on.
+ `<target>` — target extension / sip URI.
+ `target_addr` — IP/domain of the SIP entity.
+ `port` — SIP port (5060 typical).
+ `-l N` — limit number of packets sent.
+ `-h` — usage/help.

## Notes

+ Each INVITE typically opens media/ringing on the target — will tie up extensions and CPU quickly.
+ Test against your own lab PBX; production systems will page security.
+ Mitigation: SIP proxies with INVITE rate limiting/ACLs (Kamailio, Asterisk fail2ban rules).
+ On Kali: `apt install inviteflood`.
+ On Arch: `yay -S inviteflood` (AUR).
+ Check the target's logs while running (Asterisk: `/var/log/asterisk/messages`).
