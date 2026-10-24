# Introduction
+ readpst converts Outlook .pst files (e-mail archives) to standard mbox or individual message files.
+ Part of libpst, it reads both .pst and some .ost variants and handles attachments and Unicode folders.
+ Output can be imported into Linux MUA (Thunderbird, mutt) or parsed with Python's mailbox module.
+ It writes nothing to the source file: it parses the .pst in place for forensic-safe usage.

# Commands
1. **Convert a PST to an mbox file per folder:**
```bash
$ readpst -o /tmp/out file.pst
```
+ -o is the output directory; readpst creates one mbox file per folder in the .pst.

2. **Save each message as its own file and attachments separately:**
```bash
$ readpst -M -e -o /tmp/out file.pst
```
+ -M creates one file per message (each as .msg/.eml-style output); -e writes attachments as individual files next to them.

3. **Include deleted items:**
```bash
$ readpst -D -o /tmp/out file.pst
```
+ -D adds the deleted-items folder contents to the output.

## Options
+ *-o <dir>* : output directory (created on demand)
+ *-M*       : one file per message rather than a per-folder mbox
+ *-e*       : save attachments as separate files
+ *-D*       : include deleted items in the output

## Notes
+ On Kali: `apt install pst-utils` (package providing readpst).
+ On Arch: `sudo pacman -S libpst`.
+ Work on a copy of file.pst; readpst is read-only but keeps the original safe.
+ undbx.md in this folder handles Outlook Express .dbx mailboxes the same way.
