# Introduction
+ recordmydesktop is a Linux CLI desktop recorder that captures the screen (full display, window, or an x/y region) plus ambient audio (mic/pulse) into a semi-compressed Ogg **Theora** video (.ogv).
+ The .ogv (Ogg container + Theora video track + Vorbis audio) plays in VLC and most Linux players — historically "one file, social video" on Linux.
+ Classic Kali use: capture proof-of-concept of a GUI exploit, CTF walkthrough, social-engineering click paths, or client demo video for the pentest report annex.
+ Built-in markers let you define capture regions, and window override records a single app window (cursor always included if `-ffollow`).

# Commands
1. **Record the whole screen to a file:**
```bash
$ recordmydesktop -o demo.ogv
```
+ Standard usage: Ctrl+Alt+S toggles start/stop in window mode, or just Ctrl+C to end wide recording.

2. **Record a specific region (x,y,width,height, all in pixels):**
```bash
$ recordmydesktop -x 100 -y 100 --width 1024 --height 768 -o region-demo.ogv
```

3. **Capture only one window by its ID (find with xwininfo):**
```bash
$ xwininfo | grep -E "Window id"
$ recordmydesktop --windowid 0x3c00002 -o window-demo.ogv
```

4. **Reduce quality/size for embedding in a report:**
```bash
$ recordmydesktop -v_quality 30 -o low-band.ogv
```

5. **Record without audio (a silent screencast):**
```bash
$ recordmydesktop -o silent.ogv --no-sound
```

## Options
+ `-o FILE` — output file (.ogv Theora/Vorbis inside Ogg container).
+ `-x/-y/--width/--height` — capture rectangle coordinates in pixels.
+ `--windowid ID` — record the window with the selected X11 id (`xwininfo` to discover).
+ `-v_quality N` — video quality, 0 (worst) to 63 (best).
+ `--no-sound` — disable audio capture entirely.
+ `--no-cursor` — drop the mouse cursor from the recording; `--full-shots` likewise (lower CPU).
+ `--overwrite` — silently replace an existing output file.
+ `--follow` — the capture window/bounds follow the cursor across virtual desktops.

## Notes
+ Install on Kali: `apt install recordmydesktop` (and `recordmydesktop-gtk` for the GUI wrapper if you prefer).
+ Arch: `pacman -S xorg-server recordmydesktop` (built from C code; may lack pulseaudio — uses ALSA capture path).
+ Old-tech file format: .ogv/Theora struggles with H.264-only consumer apps — transcode once with `ffmpeg -i demo.ogv -c:v libx264 demo.mp4`.
+ Heavy-quality screen recording eats CPU and can slow the session — pick a low `-v_quality` for smooth long demos.
+ Modern alternative: GNOME's built-in `Ctrl+Alt+R` recorder, OBS (`pacman -S obs-studio`) for effective multi-scene capture.
