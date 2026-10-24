# Introduction
+ GQRX is a graphical SDR receiver and spectrum/waterfall analyzer supporting rtl-sdr, HackRF, funcube, Airspy, RSP and SoapySDR backends.
+ Listen to FM/AM/SSB/digital audio in real time, watch the waterfall, tune around and record a screenshot or an audio/rf sample quickly.
+ Under the hood it's GNU Radio-based, but you need zero Python — it's the easiest GUI for day-to-day RF work.

# Commands
1. **Launch GQRX:**
```bash
$ gqrx
```
+ First run asks for the device string (e.g. `rtl=0` or `hackrf`); next time it remembers.

2. **Run gqrx from the network/remote setup:**
```bash
$ gqrx --remote=127.0.0.1:7356
```
+ Shares gqrx's audio or spectrum over a TCP endpoint used by apps like `wsjtx`, `dump1090/1090` pipelines etc.

3. **Save / load your state:**
```bash
$ gqrx --delete-config
```
+ Bookmarks, gain settings and the waterfall config live in `~/.gqrx/`; deleting resets everything to defaults.

## Options
+ *--remote=host:port*   : share audio/spectrum over a TCP network session
+ *--delete-config*      : wipe saved device and settings state
+ *--list*               : list the registered device types
+ *device string*        : first-launch prompt (e.g. `rtl=0`, `hackrf=0`)

# Notes
+ On Kali: `apt install gqrx` (use `gqrx-sdr` package name on some repos).
+ On Arch: `pacman -S gqrx` (or `gqrx-git` from AUR for a newer build).
+ With an RTL-SDR you may need to disable dvb drivers: echo out the blacklist or use `rtl_test`/`rtl_fm` as a sanity check.
+ Great for discovering your signals first; for real analysis move into GNU Radio with the .iq recordings.
+ For stronger analysis of a single stream, record 96k IQ to file (File Recorder) and play the raw data back later.
