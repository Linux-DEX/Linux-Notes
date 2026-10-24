# Introduction

+ oletools is a Python suite for analyzing OLE/MS Office files (Word, Excel, PowerPoint) - key focus is malicious VBA macro extraction.
+ Core tools: `olevba` (macro + analysis), `mraptor` (malicious macro score), `oleobj` (embedded objects), `oletimes`, `oledir`.
+ olevba's pipeline scans for suspicious YARA-like indicators: AutoExec keywords, obfuscated strings, suspicious API calls.
+ Before dynamic sandbox detonation, this is the standard first-pass static triage.

# Commands

1. **Extract and analyze VBA from a macro document:**
```bash
$ olevba case01.docm
```
+ Prints every `_VBA_PROJECT` stream with decoded macros and IOC analysis.

2. **Only show the code, skip analysis:**
```bash
$ olevba -c case01.docm
```

3. **Pipe file contents into olevba:**
```bash
$ cat case01.docm | olevba -
```

4. **Score a document for malicious macros:**
```bash
$ mraptor case01.docm
$ oleobj -i case01.docm
```

5. **Enumerate OLE streams and times:**
```bash
$ oledir case01.doc
$ oletimes case01.doc
```

## Options

+ `-c`: code only, no IOC analysis.
+ `-a`: analysis only, no macro source dump.
+ `--decode`: decode obfuscated hex/base64 blobs inside the macro source.
+ `-d`: directory mode to scan a whole document collection at once.

## Notes

+ Install on Kali: `apt install oletools`.
+ Install on Arch: `pacman -S python-oletools`.
+ For files with password-protected VBA, use `msocrypto`/`msoffcrypto-tool` first, then feed the decrypted stream to olevba.
+ `olevba --decode` handles the classic Hex("...")/strings trick used by 2016-era downloader malware.
+ Remember macro-less payloads (DDE / XLM macros) are NOT caught by plain `olevba` - use `oletools.xlsb`-related bits or sandbox detonation.
