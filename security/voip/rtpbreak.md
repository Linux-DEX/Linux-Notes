# Introduction

+ rtpbreak detects and reconstructs RTP streams from live traffic or pcap captures.
+ Outputs raw audio (payload) files plus a log of each stream's metadata — handy for eavesdropping and call forensics.
+ Does not need SDP: discovers streams purely by sniffing, so it works even when signaling is encrypted/absent.

# Commands

1. **Analyze a pcap capture:**
```bash
$ rtpbreak -r capture.pcap
```
+ Writes raw payload (.raw) files and an rtp.log with stream details.

2. **Sniff RTP live from an interface:**
```bash
$ sudo rtpbreak -i eth0
```

3. **Restrict to a target address and dump raw audio:**
```bash
$ sudo rtpbreak -i eth0 -m -f "host 192.168.1.10"
```

4. **Save output to a specific directory:**
```bash
$ rtpbreak -r capture.pcap -d /tmp/rtpout
```

5. **Convert a raw RTP payload into playable WAV:**
```bash
$ sox -r 8000 -c 1 -e u-law stream0.raw stream0.wav
```
+ Payload file has no header; sample rate depends on codec (8000/16000 Hz typical).

## Options

+ `-r file.pcap` — read from capture file.
+ `-i iface` — sniff live on an interface.
+ `-d dir` — output directory.
+ `-m` — motherboard/naming mode for multiple streams.
+ `-f "bpf"` — BPF filter expression.
+ `-X` — include all detected header variations.
+ `-q` — quiet mode.

## Notes

+ Raw output needs conversion (sox/ffmpeg) with the correct codec parameters before playback.
+ Combine with tcpdump/wireshark captures taken during a call; SRTP streams will produce noise, not audio.
+ On Kali: `apt install rtpbreak`.
+ On Arch: `yay -S rtpbreak` (AUR).
+ Useful in pentest reports to demonstrate unencrypted (non-SRTP) phone calls.
