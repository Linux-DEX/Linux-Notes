# Introduction
+ mfterm is an interactive terminal for talking to Mifare Classic tags through libnfc.
+ Lets you issue commands to read, write, authenticate and dump blocks without rebuilding small scripts for each operation.
+ Supports pre-generated keys (from mfcuk / mfoc) and a "tab" to inspect tag memory live.

# Commands
1. **Start the interactive session:**
```bash
$ mfterm
```
+ It opens a heredoc-like prompt where each line is a tag operation; type `help` inside to see all verbs.

2. **Common internal commands:**
```bash
$ mfterm
> login a FFFFFFFFFFFF
> read 0x04 dump.bin
> write 0x04 data.bin
```
+ `login` authenticates a block's sector, then `read`/`write` accept a block number and file.

3. **Load a key file once then work:**
```bash
$ mfterm -k mykeys.keys
```
+ Everything else runs from the interactive prompt.

## Options
+ *-k*   : key file to preload known keys into the session
+ *-i*   : specify an alternative NFC reader device
+ *-v*   : verbose printing of each APDU exchange

# Notes
+ On Kali: `apt install mfterm`.
+ On Arch: install via AUR.
+ Needs `libnfc` and a working reader — run `nfc-list` first to confirm the hardware hangs up correctly.
+ Great companion to mfoc/mfcuk: once keys are recovered, mfterm is the fastest way to inspect or rewrite individual blocks.
+ Because it is interactive, it's best in a tmux pane while you keep aircrack-style tools running elsewhere.
