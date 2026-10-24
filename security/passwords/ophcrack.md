# Introduction
+ OphCrack is a rainbow-table based Windows password cracker (also supports Unix/Linux/Mac hashes via plugins).
+ Best known for its Live CD that boots a machine and dumps/cracks the local hashes in a GUI.
+ Modern usage is mostly `ophcrack-cli` on systems where the GUI is not wanted.

# Commands
1. **Start the GUI:**
```bash
$ ophcrack
```
+ Load hashes, select rainbow tables, and watch the cracking columns run.

2. **Run the command-line edition:**
```bash
$ ophcrack-cli --help
```
+ Lists all supported CLI options; very useful for batch cracking on servers.

3. **Crack hashes from a task file:**
```bash
$ ophcrack-cli --load-tasks task.txt -r
```
+ `task.txt` is in the ophcrack task format (hash lines plus table folder path).

4. **Dump local hashes and run the cracking immediately:**
```bash
$ sudo ophcrack-cli --load-tasks task.txt -r
```
+ Hashes are usually obtained separately with `samdump2`/`pwdump`, then given to ophcrack.

## Options
+ *--load-tasks <file>* : Load a task file with hashes/tables to crack.
+ *-r*                  : Run immediately after loading.
+ *--dump-with-cmd=*    : Pull hashes by running a dump command.
+ *-e*                  : Ask ophcrack to attempt to dump local hashes itself where supported.

## Notes
+ On Kali: `apt install ophcrack` (Kali repo; the cli tool may be `ophcrack-cli`).
+ On Arch: `yay -S ophcrack` (install via AUR).
+ Mostly a GUI/CD-oriented tool today; `john` or `hashcat` handle Windows hashes more flexibly.
+ Rainbow tables only crack weak LM/NTLM hashes; modern Windows disables LM by default.
+ Rainbow tables for real use are large (multi-GB) - keep them on fast disk.
