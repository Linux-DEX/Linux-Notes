# Introduction

+ rtpflood floods live RTP audio streams with garbage packets — pouring junk into a call's media path.
+ Disrupts active VoIP calls by overloading the ports carrying RTP — the caller hears noise / silence / stuttering.
+ Short-note utility from the VoIP stress suite (analogous to rtpbreak's inverse).
+ Doesn't touch signaling — floods the low-latency audio layer directly.

# Commands

1. **Flood a target IP's RTP ports:**
```bash
$ rtpflood -s 192.168.1.10
```

2. **Flood with a source spoof and port range:**
```bash
$ rtpflood -p 5004 -e 100 -s 192.168.1.10
```

3. **Show help / usage:**
```bash
$ rtpflood -h
```

## Options

+ `-s target_ip` — destination IP to flood.
+ `-p port` — base RTP port (5004 typical).
+ `-e count` — number of packets / stream count.
+ `-h` — usage/help.

## Notes

+ Requires knowledge of active RTP ports — discover them first with rtpbreak or wireshark.
+ Works only on unencrypted RTP; SRTP streams will silently reject the junk.
+ On Kali: `apt install rtpflood`.
+ On Arch: `yay -S rtpflood` (AUR).
+ Disruption stops when the flood stops — no permanent corruption, but the call audio is ruined in the interim.
+ Strictly lab-only in practice; unauthorized RTP jamming is illegal in most jurisdictions.
