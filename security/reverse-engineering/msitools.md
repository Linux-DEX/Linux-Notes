# Introduction

+ msitools is a GNOME-hosted suite for inspecting AND building Windows Installer (.msi) packages on Linux.
+ `wixl` implements the WiX XML dialect to compile your own .msi from a `.wxs` file.
+ Inspection tools (`msiinfo`, `msidump`, `msiextract`) let you pull files, properties, and databases out of an .msi without Windows.
+ Practical for malware analysts inspecting malicious installers and for packaging tools aimed at Windows from a Linux CI.

# Commands

1. **Build an .msi from a WiX file:**
```bash
$ wixl -o out.msi input.wxs
```

2. **Inspect the installed package database:**
```bash
$ msiinfo out.msi
```
+ Shows summary properties (creator, time, arch).

3. **Dump embedded cab/files from an .msi:**
```bash
$ msidump out.msi
$ msiextract out.msi
```

4. **List tables in the installer database:**
```bash
$ msiinfo export out.msi File
```

## Options

+ `wixl -o <filename>`: name of the output .msi.
+ `msiinfo export <pkg> <table>`: dump rows from a named table (File, Product, Property).
+ `msiextract -C <dir>`: extract files into a target directory.
+ `msidump`: dumps embedded files/streams with names derived from the package.

## Notes

+ Install on Kali: `apt install msitools` (wixl, msiinfo, msidump, msiextract all included).
+ Install on Arch: `pacman -S msitools`.
+ Building complex WiX features (patches, custom actions) is limited; wixl handles commonly_USED elements well.
+ Extracting suspicious .msi files: run inside an isolated dir; the CAB payloads are extracted via `msiextract`.
+ Under the hood, .msi = OLE2 container; `olefile` can also see top-level streams for quick peeking.
