# Introduction

+ rtpinsertsound injects an audio file into a live, in-progress RTP audio stream (an active phone call).
+ Works on the wire by crafting RTP packets with a chosen payload — the receiving party hears the sound.
+ Part of the same toolkit family as rtpmixsound/rtpflood; needs no control of the phones.
+ Demonstrates that an unauthenticated attacker on the same network can manipulate ongoing calls.

# Commands

1. **Inject a .wav file into a stream matching a target:**
```bash
$ rtpinsertsound -f sound.wav 192.168.1.10 5060 eth0 100 1000 192.168.1.20
```
+ Roughly: target IP, port, interface, and stream matching parameters — see `-h` for the exact positional order of your build.

2. **Loop the sound continuously:**
```bash
$ rtpinsertsound -f sound.wav -c 192.168.1.10 5060 eth0
```
+ `-c` repeats the injected audio for the live call duration.

3. **Show usage/help:**
```bash
$ rtpinsertsound -h
```

## Options

+ `-f file.wav` — audio file to inject (mu-law/a-law WAV).
+ `-c` — repeat/loop the sound.
+ `-D` — delay between loops or packets.
+ `-v` — verbose logging of injected packets.

## Notes

+ Audio must be sampled at the codec's rate (typically 8000 Hz mono, PCM/u-law) or you'll hear noise.
+ Only affects unencrypted RTP; SRTP streams will reject or garble injected packets.
+ On Kali: `apt install rtpinsertsound`.
+ On Arch: `yay -S rtpinsertsound` (AUR).
+ Unauthorized injection into phone calls is illegal in most jurisdictions — lab only.
