# Introduction
+ CHIRP is an open-source tool to program memories (frequencies, call signs, tones, DTMF) into handheld and mobile amateur radios.
+ Reads the current config from a radio, lets you edit it in a spreadsheet-like grid, and writes it back through the interface offered by the radio's firmware.
+ Supports dozens of vendors (Baofeng, Yaesu, Icom, Wouxun, Kenwood, TyT …) and can clone a config between two radios.

# Commands
1. **Launch the GUI (chirpw is the classic entry point):**
```bash
$ chirpw
```
+ Opens the main editor; select Radio → Download from Radio first to pull the current memory map.

2. **With newer CHIRP-next installed use:**
```bash
$ chirp
```
+ Same behavior; the binary name changed when the tool was modernized.

3. **Load an existing image file instead of the radio:**
```bash
$ chirp myimage.img
```

# Notes
+ On Kali: `apt install chirp`.
+ On Arch: install via AUR (`yay -S chirp`), or `pip install chirp-next` for the Python-next variant.
+ You need a USB adapter (Kenwood plug, Baofeng K-plug, programming cable) and often a udev rule for the Prolific pl2303 clone chip.
+ Only edit after a Download from Radio; writing a blank template wipes the radio's memory.
+ Keep `.img` backups per radio model — you can reset a bricked channel layout any time.
+ GUI-only workflow: there is no headless mode, so keep a desktop session around for the actual programming step.
