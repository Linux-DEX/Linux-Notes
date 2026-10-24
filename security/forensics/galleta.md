# Introduction
+ galleta examines Internet Explorer cookie index.dat files and prints their contents.
+ Output is tab-separated: cookie name, value, host/domain, flags and expiry, one line per cookie.
+ Same family (and author style) as pasco, which handles the history/index.dat files.

# Commands
1. **Dump a cookie index.dat to text:**
```bash
$ galleta index.dat > cookies.txt
```
+ Redirect the output; the parser prints a plain table and no progress noise.

2. **Filter the dump for one domain:**
```bash
$ galleta index.dat | grep 'example.com'
```
+ The tab-separated layout makes grep/awk filters trivial.

3. **Archive all cookie hosts seen in the file:**
```bash
$ galleta index.dat | cut -f3 | sort -u
```
+ Combine with readpst/undbx output in a timeline later.

## Options
+ galleta takes a single argument (the index.dat file) and has no flags.

## Notes
+ On Kali: `apt install galleta`.
+ On Arch: install via AUR (`yay -S galleta`).
+ Only the legacy IE cookie index.dat format is supported (pre-IE10).
+ See pasco.md in this folder for the history/cache index.dat files of the same era.
