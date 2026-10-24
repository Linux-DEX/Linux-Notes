# Introduction
+ pdfid scans PDF files for keywords that indicate risky content: /EmbeddedFile, /JavaScript, /OpenAction, /Launch, /URI...
+ It does not parse the PDF structure, which makes it fast and hard to fool with malformed files.
+ It reports per-keyword match counts, enabling a quick benign/malicious triage decision.
+ Written by Didier Stevens; the companion parser pdf-parser.md is in this folder.

# Commands
1. **Report the counts of the default keyword set:**
```bash
$ pdfid file.pdf
```
+ All zeros for /JavaScript, /OpenAction and /Launch is the usual clean baseline.

2. **Add extra strings to the search:**
```bash
$ pdfid -s GetHTTP file.pdf
```
+ -s searches for an additional string (e.g. a suspicious API name) alongside the default keywords.

3. **Scan a whole folder of PDF samples:**
```bash
$ for f in /mnt/samples/*.pdf; do pdfid "$f"; done
```
+ pdfid prints one report block per file, ready for skimming or grep.

## Options
+ *-s <string>* : add an extra search string to the default set
+ *-n <num>*   : display only keywords whose count is at least this number

## Notes
+ On Kali: `apt install pdfid`.
+ On Arch: install via AUR (`python-pdfid`) or `pip install pdfid`.
+ High /OpenAction, /Launch or /JavaScript counts need deeper parsing — hand the file to pdf-parser.
+ Always run pdfid first in malware analysis: it is safe on corrupt, password-protected or exploit-laden PDFs.
