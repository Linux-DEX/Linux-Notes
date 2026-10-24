# Introduction
+ bulk_extractor scans disk images, pcaps or files at the byte level and extracts structured features.
+ It pulls emails, phone numbers, credit card numbers, URLs, EXIF, JSON, KML and more without parsing the filesystem.
+ Results are written as per-feature text files (email.txt, url.txt...) into one output directory.
+ Because it is filesystem-agnostic, deleted and unallocated data comes out too; it is also used on RAM dumps.

# Commands
1. **Scan an image into an output directory:**
```bash
$ bulk_extractor -o /tmp/out image.dd
```
+ The output directory must not exist beforehand; bulk_extractor reports progress as it scans.

2. **Enable one scanner, disable another:**
```bash
$ bulk_extractor -e jpeg -x accts -o /tmp/out image.dd
```
+ -e turns on a feature scanner (e.g. jpeg carving), -x turns one off (e.g. account-number detection).

3. **Control thread count on a multicore box:**
```bash
$ bulk_extractor -j4 -o /tmp/out image.dd
```

## Options
+ *-o <dir>*            : output/report directory (must not exist yet)
+ *-e <scanner>* / *-x <scanner>* : enable / disable a named scanner
+ *-j <num>*            : number of worker threads

## Notes
+ On Kali: `apt install bulk-extractor`.
+ On Arch: install via AUR (`yay -S bulk_extractor`).
+ Every result file includes offset entries — follow those offsets with xxd/HexWalk (hexwalk.md here) for context.
+ REPORT.xml in the output directory summarizes what each scanner returned; grep the txt outputs first.
+ For network captures, Wireshark/tshark (see security/network/wireshark.md) handle protocol reassembly that bulk_extractor does not.
