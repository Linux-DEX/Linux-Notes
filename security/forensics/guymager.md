# Introduction
+ Guymager is a Qt-based GUI tool for forensic disk imaging.
+ It writes EWF (.E01) images with compression and case metadata, plus plain raw dd and AFF images.
+ Several devices can be imaged at once, and hashes (MD5, SHA-1/256) are computed during acquisition.
+ It has desktop-centered metadata handling similar to Tools in the Kali forensic menu.

# Commands
1. **Launch Guymager (root rights are needed to read devices):**
```bash
$ sudo guymager
```
2. **Launch with a custom settings file:**
```bash
$ sudo guymager -c /etc/guymager/guymager.cfg
```

Typical acquisition flow in the GUI:
+ Select the device in the left pane, right-click it and choose "Acquire image".
+ Pick the format: EWF (.E01) for compression and metadata, DD for maximum compatibility.
+ Set the Case Info fields, split size, compression level and the hash algorithms to compute.
+ The image starts writing immediately; statuses, speed and journaling show in the status bars.

## Options
+ *-c <file>* : use an alternative configuration file instead of the default one

## Notes
+ On Kali: `apt install guymager`.
+ On Arch: install via AUR (`yay -S guymager`).
+ Write the output to a different disk than the one being imaged.
+ Verify the finished image (built-in verify option) before analysis.
+ A hardware write blocker plus Guymager's E01 output is the standard lab setup; see libewf.md in this folder for the CLI alternative.
