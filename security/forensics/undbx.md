# Introduction
+ undbx extracts messages out of Outlook Express .dbx mailbox files to standard .eml files.
+ It also recovers deleted messages still stored inside a .dbx, which normal Outlook tools skip.
+ It can process a whole mail directory (all .dbx files) in one run.
+ It is a small C utility; no Outlook/Windows setup is needed.

# Commands
1. **Extract all messages from a .dbx file:**
```bash
$ undbx -o /tmp/out Inbox.dbx
```
+ -o sets the output directory; each message becomes a numbered .eml file.

2. **Process every .dbx in a mail folder at once:**
```bash
$ undbx -o /tmp/out /mnt/winbox/OutlookExpress
```
+ Point it at the Outlook Express mail directory and it walks all mailboxes.

3. **Check message counts in each source file as you go:**
```bash
$ ls *.dbx | while read f; do cp "$f" /tmp/; undbx -o /tmp/out /tmp/"$f"; done
```
+ Work on copies under /tmp so the original mail store is never touched.

## Options
+ *-o <dir>* : output directory for the .eml files

## Notes
+ On Kali: `apt install undbx`.
+ On Arch: install via AUR (`yay -S undbx`).
+ .eml files open directly in Thunderbird or can be parsed with Python's email module.
+ readpst.md in this folder handles Outlook .pst archives; undbx covers the older .dbx format.
