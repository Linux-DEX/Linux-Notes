# Introduction
+ HackRF One is an open-source SDR covering roughly 1 MHz to 6 GHz; the `hackrf_*` CLI tools drive it for spectrum capture and RF replay/transmit.
+ `hackrf_info` reports the device and firmware, `hackrf_transfer` records IQ samples to a file or transmits a previously recorded one.
+ Frequencies outside legal ISM/amateur bands or with excess TX power are illegal to use — stick to your authorized test targets.

# Commands
1. **Identify the attached HackRF:**
```bash
$ hackrf_info
```
+ Shows serial number, firmware version and part ID; run it first every time.

2. **Record RF to a file (receiver mode):**
```bash
$ hackrf_transfer -r capture.wav -f 88100000 -a 1 -s 8000000 -l 32 -g 32 -n 1000000
```
+ `-f` center frequency in Hz, `-a` antenna port, `-s` sample rate, `-l/-g` LNA/VGA gains, `-n` samples to record.

3. **Transmit a previously captured file:**
```bash
$ hackrf_transfer -t replay.iq -f 433920000 -a 1 -s 2000000 -x 35 -R
```
+ `-t` the IQ file to emit, `-x` TX gain, `-R` continues repeating the file.

4. **Calibrate / sweep mode:**
```bash
$ hackrf_sweep -f 1000:6000
```
+ Sweeps a frequency range and prints/amplifies spectrum data (in GHz ranges).

## Options
+ *-r*   : read/receive into an IQ file
+ *-t*   : transmit an IQ file
+ *-f*   : center frequency in Hz
+ *-a*   : enable antenna port power (1 = on)
+ *-s*   : sample rate
+ *-l*   : LNA IF gain (dB, 0–40 in steps of 8)
+ *-g*   : VGA baseband gain (dB, 0–62 in steps of 2)
+ *-x*   : TX VGA gain (dB, 0–47 in steps of 1)
+ *-n*   : number of samples to capture
+ *-R*   : repeat the transmission

# Notes
+ On Kali: `apt install hackrf` (pulls libhackrf and most tools).
+ On Arch: `pacman -S hackrf`.
+ Firmware updates go through the DFU-mode bootloader: `hackrf_update -f <bin>`.
+ Run `hackrf_info` after every firmware change; raw hackrf_transfer needs big sample rates for full accuracy — verify with `hackrf_sweep`.
+ Common companion: record the raw .iq into gqrx/`csdr`/gnuradio filesinks for further analysis.
