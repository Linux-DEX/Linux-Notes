# Introduction
+ wordlists is a Kali metapackage/script that manages the default wordlists shipped on Kali (rockyou, dirb files, wfuzz lists...).
+ Most lists are stored gzipped under `/usr/share/wordlists/` and need extraction before some tools can read them.
+ The `wordlists` command wraps the common operations: list, decompress, install extra lists from the Kali repo.

# Commands
1. **See what wordlists are installed:**
```bash
$ wordlists
```
+ With no arguments it prints usage and the current list inventory.

2. **Extract the classic rockyou list for use:**
```bash
$ wordlists -r rockyou.txt
```
+ Decompresses the gzipped copy into `/usr/share/wordlists/rockyou.txt`.

3. **Decompress another shipped wordlist:**
```bash
$ wordlists -r wfuzz.txt
```

4. **Install additional wordlist packages from the Kali repo:**
```bash
$ wordlists -i phantom-wifiv3.txt
```
+ `-i` fetches an extra wordlist offered by the Kali wordlists repo.

5. **Check that rockyou is readable by a cracker:**
```bash
$ wc -l /usr/share/wordlists/rockyou.txt
```

## Options
+ *-r <list>*      : Restore/decompress the given wordlist into place.
+ *-l*             : List available and installed wordlists.
+ *-i <list>*      : Install an extra wordlist package from the repo.
+ *-d <dir>*       : Show or force the wordlists directory.

## Notes
+ On Kali: `apt install wordlists` (brings in the metapackage; many lists are preinstalled).
+ On Arch: no equivalent package - install lists manually from GitHub or `yay -S seclists` for a similar collection.
+ rockyou.gz must often be extracted before tools like john or aircrack-ng will read it.
+ Point tools at full paths such as `/usr/share/wordlists/rockyou.txt`; avoid copying into your home.
+ Use `gzip -d` directly if you prefer not to use the wrapper script.
