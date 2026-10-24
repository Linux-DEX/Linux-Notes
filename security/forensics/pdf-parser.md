# Introduction
+ pdf-parser parses the raw objects of a PDF without decompressing them, exposing structure as the file really stores it.
+ By the same author as pdfid (this folder); it is Python and runs from source anywhere.
+ Ideal for analyzing malicious or malformed PDFs where normal viewers hide the payload.
+ Prints object streams, dictionaries, filters and byte offsets for manual debugging.

# Commands
1. **Show object 1 in detail:**
```bash
$ pdf-parser --object 1 file.pdf
```
+ Object numbers come from pdfid triage or from scanning the file top to bottom.

2. **Search for objects containing a keyword:**
```bash
$ pdf-parser --search OpenAction file.pdf
```
+ --search finds objects that reference the string, e.g. auto-execution or embedded JavaScript.

3. **Dump a decompressed stream:**
```bash
$ pdf-parser --object 10 --filter --raw file.pdf
```
+ --filter decodes stream filters (e.g. FlateDecode); --raw prints data without debug metadata.

## Options
+ *--object <num>* : print a specific object
+ *--search <str>* : find objects containing a string
+ *--filter*       : decompress (decode) streams
+ *--raw*          : raw string output, no debug details
+ *--extract*      : extract embedded files from the PDF

## Notes
+ On Kali: `apt install pdf-parser`.
+ On Arch: install via AUR or `pip install pdf-parser`.
+ Start every analysis with pdfid.md; pdf-parser is magnifying glass, not triage tool.
+ Run it from source when repo versions lag: `python3 pdf-parser.py --help`.
