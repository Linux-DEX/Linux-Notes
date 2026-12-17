# Introduction

+ minicom is a text-mode serial communication program. It is modeled on the MS-DOS program Telix.
+ It connects to a serial port: a modem, a serial console, a router console port, a switch, or an embedded device.
+ It gives a full-screen terminal and emulates ANSI and VT102 terminals.
+ It has a dialing directory, capture-to-file logging, key remapping, and a scripting language (`runscript`).
+ In security work, it is the normal way to open a console on network gear and embedded boards with a USB-to-serial adapter.
+ It is not a scanner or an attack tool. It is a terminal for a serial line.

# How it works

```
 Laptop USB port  --- /dev/ttyUSB0 ---  USB-to-serial adapter  ---  console port (router, switch, SBC)
                                     (RS-232 or TTL UART)
```

+ You set the device, the baud rate, and the serial format (for example 8N1) in minicom setup.
+ The format must match the device. A wrong baud rate shows garbage text.
+ The default setup screen is in English. Run `minicom -s` to enter the setup menu.
+ On Linux, your user needs access to the serial device. On Debian/Kali the group is `dialout`; on Arch the group is `uucp`.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install minicom
```

2. **Find the serial device:**
```bash
$ ls -l /dev/ttyUSB* /dev/ttyACM* /dev/ttyS*
$ dmesg | tail -20
```
+ A USB adapter usually shows as `/dev/ttyUSB0` or `/dev/ttyACM0`. A built-in COM port is `/dev/ttyS0`.

3. **Give your user access to the serial device:**
```bash
$ sudo usermod -aG dialout "$USER"
```
+ Log out and back in for the group change. On Arch, replace `dialout` with `uucp`.

4. **Open the setup menu:**
```bash
$ sudo minicom -s
```
+ Select **Serial port setup**. Set the device (for example `/dev/ttyUSB0`), the baud rate, and `8N1`. Set hardware flow control to `No` unless the device needs it.
+ Select **Save setup as dfl** to keep the settings. Then select **Exit**.

5. **Open a serial console at 115200 baud:**
```bash
$ minicom -D /dev/ttyUSB0 -b 115200
```

6. **Open a console at 9600 baud:**
```bash
$ minicom -D /dev/ttyS0 -b 9600
```

7. **Save the session output to a file:**
```bash
$ minicom -D /dev/ttyUSB0 -b 115200 -C console.log
```
+ The capture starts at once. Check the file permissions if it contains passwords or device configuration.

8. **Show raw output in hex:**
```bash
$ minicom -D /dev/ttyUSB0 -b 115200 -H
```

9. **Run a script when minicom starts:**
```bash
$ minicom -D /dev/ttyUSB0 -b 115200 -S /path/to/login.script
```
+ `runscript` accepts commands such as `send`, `expect`, `sleep`, `goto`, and `log`. See `man runscript`.

10. **Exit minicom:**
```text
Press Ctrl+A, release the keys, then press X.
```
+ Press `Ctrl+A`, then `Z` for the help screen. `Ctrl+A`, then `Q` quits without resetting the modem.

## Options

+ `-D, --device <path>` — serial device. The default comes from the config file.
+ `-b, --baudrate <rate>` — set the baud rate, for example 9600, 115200, or 921600.
+ `-s, --setup` — open the setup menu.
+ `-C, --capturefile <file>` — write the session output to a file.
+ `-H, --displayhex` — show output in hex.
+ `-8, --8bit` / `-7, --7bit` — choose the character width.
+ `-o, --noinit` — do not initialize the modem or lock files at startup.
+ `-S, --script <file>` — run a `runscript` file at startup.
+ `-d, --dial <entry>` — dial an entry from the dialing directory.
+ `-h, --help` — show the help.

## Notes

+ Kali: `sudo apt install minicom`. The default metapackage includes it.
+ Arch: `sudo pacman -S minicom`. Add your user to the `uucp` group.
+ The configuration directory is `/etc/minicom` for system settings, and `~/.minicom` for your own.
+ File transfers use ZMODEM, YMODEM, and XMODEM helpers from the `lrzsz` package. Install `lrzsz` if you need to send a file over the console.
+ A console cable is a common way into network devices. Use a console connection to view the boot log, reset a password in a lab, or check the device configuration. Change the default console password if the device allows it.
+ If the screen shows garbage, the baud rate is probably wrong. Check the device manual. Common rates are 9600 and 115200.
+ Some devices need a null-modem adapter or a crossover cable. Check the cable before you change the settings.
