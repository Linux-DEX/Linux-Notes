# Introduction
+ hash-identifier is a legacy interactive tool that guesses the hash type of a pasted string.
+ It runs in an interactive prompt where you paste a hash and it lists probable formats.
+ It has been superseded by `hashid`, which supports more formats and works on files directly.

# Commands
1. **Start the interactive prompt:**
```bash
$ hash-identifier
```
+ Paste a hash at the `HASH:` prompt and it prints a list of probable hash types.

2. **Pipe a hash straight into it:**
```bash
$ echo '5f4dcc3b5aa765d61d8327deb882cf99' | hash-identifier
```
+ Faster than typing, fine for one-off questions.

3. **Clear the prompt and try another hash:**
```bash
> 03c333fa2f0e8b8b81d5440f8f8c1fbb
```
+ It loops indefinitely; press `Ctrl+D` or `quit` to exit.

4. **Identify a john/hcat-format-friendly bcrypt hash:**
```bash
$ echo '$2b$12$S8hxVbPrdBpjY9ZfQXGB0e9r2I1BBqf8S3r7eAsueNR5KnRB9hPFe' | hash-identifier
```
+ Long, distinct-format hashes are usually identified cleanly as bcrypt.

## Notes
+ On Kali: `apt install hash-identifier` (present mainly in older Kali releases).
+ On Arch: `yay -S hash-identifier` (install via AUR); prefer `pacman -S hashid` instead if unsure.
+ Compared with `hashid`: hash-identifier is interactive and covers fewer formats; hashid is faster, scriptable and more current.
+ Verify a matched type by feeding a known hash through the same result set.
+ Use hash-identifier only when you have no better option; hashid is the modern CLI for this task.
