# Introduction
+ HexWalk is an open-source GUI hex editor, viewer and binary analysis tool.
+ It offers hex/binary views, byte and pattern search, in-place editing, hashes and entropy views.
+ Analysis features include strings extraction, similarity/compare between two files and byte statistics.
+ A Qt cross-platform tool, popular as a "quick first look" tool in forensic and reverse-engineering work.

# Commands
1. **Open a file in HexWalk:**
```bash
$ hexwalk firmware.bin
```
+ sudo only when the file is root-owned, such as a raw forensic image copy.

## Options
+ HexWalk takes at most a file argument; everything else is driven from the GUI menus and tabs.

Typical GUI workflow:
+ Use Open to load a file; the hex view is the main pane, with search and navigation on the side.
+ Try the analysis tabs for strings, entropy and byte histograms — entropy quickly shows encrypted/compressed regions.
+ Compare two files with the built-in diff view to spot what changed between versions.
+ Use the goto/offset search to jump straight to a byte offset from carving reports (e.g. bulk_extractor hits).
+ Strings output feeds greppable timelines; the histogram shows regions of constant padding.
+ Export an edited copy as a new file, never over the original image.
+ Save before editing a working copy: keep the original image read-only and open a duplicate.

## Notes
+ On Kali: `apt install hexwalk`.
+ On Arch: install via AUR (`yay -S hexwalk`).
+ The alpha status means occasional rough edges; verify anything you edit with hashes afterwards.
+ CLI alternatives for scripting: xxd, od and hexdump.
+ Hashes computed inside HexWalk help you prove a working copy still matches the source image.
+ For scripted bulk workflows, prefer Python; use HexWalk for interactive inspection only.
