# Introduction
+ GNU Radio is the open-source signal-processing framework for software-defined radio: build a graph ("flowgraph") of processing blocks to capture, filter, demodulate, encode or transmit RF.
+ The graphical designer GNU Radio Companion (GRC) ships with it, so most work is done by wiring blocks (osmosdr/SoapySDR source, FFT, demodulators, file sink…).
+ Supports RTL-SDR, HackRF, USRP, Pluto and more through gr-osmosdr / SoapySDR drivers; it's the base of larger projects and protocols like GSM decoding (gr-gsm).

# Commands
1. **Install GNU Radio + the graphical companion:**
```bash
$ apt install gnuradio gnuradio-dev gr-osmosdr
```
+ On Kali this pulls GNU Radio Companion and the SDR I/O blocks.

2. **Launch the flowgraph designer:**
```bash
$ gnuradio-companion
```
+ Drag blocks (Osmosdr Source, FFT sink, audio sink), connect them, then press F6 to generate and run the flowgraph from Python.

3. **Run a generated flowgraph:**
```bash
$ python3 top_block.py
```
+ GRC saves .grc files that generate Python; you can also run them headless without the GUI.

## Options
+ Most options live in GRC as block parameters rather than CLI flags:
+ *top_block.grc*   : the flowgraph file you edit; F6 generate + F5 shift-run
+ *--args*          : pass driver parameters like `rtl,numchan=2` or `hackrf` to the Osmosdr/Soapy source block

# Notes
+ On Kali: `apt install gnuradio` (see above for dev modules).
+ On Arch: `pacman -S gnuradio` or `yay -S gnuradio-git` for the bleeding edge.
+ SDR front-ends need drivers: `apt install rtl-sdr hackrf soapy-sdr soapy-remote gr-osmosdr` covers the usual dongles.
+ Start small — a "Osmosdr → Narrowband FM → Audio sink" flowgraph proves your hardware chain in a few minutes.
+ GRC files portable: share your .grc XML; anyone with GNU Radio opens and tweaks it — far easier than code.
