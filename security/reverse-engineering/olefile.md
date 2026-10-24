# Introduction

+ olefile is a thin Python library for reading OLE2 / Compound File Binary (CFB) containers - the format behind .doc, .xls, and .msi files.
+ Focused scope: read streams, list the directory, parse metadata strings; no heuristics like oletools.
+ CLI wrapper exists too (`olefile <file>` lists streams), used manually as a quick stream peek.
+ Everything is read-only and easy to wire into your own scripts.

# Commands

1. **List OLE streams with the CLI:**
```bash
$ olefile document.doc
```

2. **Python snippet enumerating streams:**
```bash
$ python3 -c "import olefile; ole = olefile.OleFileIO('document.doc'); print(ole.listdir())"
```

3. **Extract a single stream (e.g., VBA macro container):**
```bash
$ python3 -c "import olefile; ole = olefile.OleFileIO('document.doc'); data = ole.openstream('1Table').read(); open('out.bin','wb').write(data)"
```

4. **Show metadata strings:**
```bash
$ python3 -c "import olefile; meta = olefile.OleFileIO('doc.doc').get_metadata(); print(meta.author, meta.last_saved_time)"
```

## Options

+ Library API: `olefile.OleFileIO(path)`, `openstream(name)`, `get_metadata()`, `write_stream` is not supported (RD only).
+ CLI accepts a single file argument and dumps directory/stream listing.

## Notes

+ Install on Kali: `apt install python3-olefile`.
+ Install on Arch: `pacman -S python-olefile`.
+ It pairs hand-in-hand with `oletools` - the suite uses olefile under the hood.
+ For `.msi` installers use `msitools`'s `msidump` too, but olefile reads base OLE metadata of msi packages.
+ Read-only intent: it can't write OLE back; use `oletools` or `olevba` for patch flows.
