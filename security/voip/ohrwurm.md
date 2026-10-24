# Introduction

+ ohrwurm is a small RTP eavesdropping tool — it patches taps into existing audio streams and lets you listen to live calls.
+ Sniffs RTP flows on the wire, reconstructs them, and pipes the audio out (G.711 codec support).
+ Short-note, proof-of-concept quality; works only on unencrypted RTP.
+ Nice complement to rtpbreak for hands-on network tapping demos.

# Commands

1. **Start eavesdropping on an interface for RTP:**
```bash
$ sudo ohrwurm eth0
```
+ Listens, detects RTP streams, and outputs the identified call audio.

2. **Show help/usage:**
```bash
$ ohrwurm -h
```

3. **Restrict to a target conversation:**
```bash
$ sudo ohrwurm eth0 host 192.168.1.10 and udp portrange 10000-20000
```

## Options

+ `<interface>` — position arg, capture interface.
+ BPF filter expression — limit which flows are tapped.
+ `-h` — usage/help.

## Notes

+ G.711 / u-law only in the common build; other codecs come out as noise.
+ Doesn't decode SIP signaling — pair with sipsak/wireshark to see who is talking to whom.
+ On Kali: `apt install ohrwurm` (may need to build from source if the package is dropped).
+ On Arch: `yay -S ohrwurm` (AUR).
+ Not maintained actively — rtpbreak + sox is often the better modern pipeline.
