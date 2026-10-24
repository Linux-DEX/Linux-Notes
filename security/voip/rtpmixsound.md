# Introduction

+ rtpmixsound mixes an audio file into existing in-progress RTP audio streams (live calls), e.g. injecting adverts or background noise.
+ Differs from rtpinsertsound: instead of replacing/overlaying, it mixes the new audio over the stream's payload.
+ Short-note tool from the same toolkit family (rtpbreak / rtpinsertsound / rtpflood).
+ Proof-of-concept for showing lack of integrity protection on plain RTP calls.

# Commands

1. **Run with the standard positional arguments:**
```bash
$ rtpmixsound -f advert.wav target_ip port interface
```
+ Exact arg order varies by build — always check `rtpmixsound -h` first.

2. **Show help / usage:**
```bash
$ rtpmixsound -h
```

3. **Loop the mixed audio for the call duration:**
```bash
$ rtpmixsound -f advert.wav -c target_ip 5060 eth0
```

## Options

+ `-f file.wav` — audio file to mix into the stream.
+ `-c` — keep looping during the call.
+ `-i interface` — capture/inject network interface.
+ `-v` — verbose output.

## Notes

+ Needs the codec-matched WAV (8000 Hz mono typically) to sound intelligible.
+ Only works on unencrypted RTP; useless against SRTP.
+ On Kali: `apt install rtpmixsound`.
+ On Arch: `yay -S rtpmixsound` (AUR).
+ Use the rtpbreak toolkit family together for capture → modify → replay style demos.
