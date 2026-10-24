# Introduction
+ Stegano Suite (stegosuite) is a graphical steganography tool on Linux for hiding payloads inside **BMP, GIF, JPG, MP3, OGG** files.
+ It embeds messages with standard embedding routines (LSB/patchwork) and can also encrypt-then-embed passphrases less visually obtrusive than steghide.
+ The GUI makes it by far the easiest intro stego tool: open an image, check a hidden file, set the passphrase, click Hide — good for classes.
+ What it **can't** read: pre-existing steghide/outguess payloads; it's its own format family. Piggyback it beside extractors.

# Commands
1. **Launch the GUI:**
```bash
$ stegosuite
```
+ Visual workflow: File→Open image → enter message + optional passphrase → Embed.

2. **Extract in the same GUI:** reopen the embedded file, type the passphrase, click Extract.
```bash
$ stegosuite
```
+ Round-trip is a 30-second demo — very fast for training classes.

3. **Work a CLI batch or headless system? Cross-reference:**
```bash
$ steghide info picture.jpg        # cross-ref: steghide note
$ stegseek --crack picture.jpg     # cross-ref: stegseek note if this repo's got one
```
+ Stegano Suite handles its own containers only — use the CLI tools for those formats.

4. **Quick check for what can be embedded (free space heuristic):**
```bash
$ python3 -c "from PIL import Image; im=Image.open('a.bmp'); print(im.size, im.mode)"
```
+ LSB capacity ≈ pixels×3 bits for BMP; the GUI shows looming size feedback, but a quick sanity check helps before failing an embed.

5. **Filetype sanity after embedding (should still be valid media):**
```bash
$ file embedded.jpg && python3 -m PIL -c-m v
```
+ If an extraction fails, `file`/`exiftool` check whether the carrier got corrupted.

## Options (GUI)
+ Supported carriers: BMP (LSB), GIF (LSB-ish/color), JPG (DCT), MP3/OGG (audio layer).
+ Both **text messages** and binary **file attachments** can be embedded at once.
+ Optional symmetric password — clean embedded data with no passphrase is still steghide-compatible-ish to casual eyes.
+ No CLI mode is exposed — this is GUI-only, hence less attractive for automated tests.

## Notes
+ Install on Kali: `apt install stegosuite` (Java-based GUI; needs a working display).
+ Arch: `yay -S stegosuite` (AUR).
+ Cross-references in this repo: [[security/steganography/stegsnow]] for whitespace text files, [[security/steganography/outguess]] for JPEG CLI embedding, plus any steghide note for the mainstream JPEG classic and its brute-force companions.
+ Detection story: LSB carriers fall to chi-squared/RS analysis — don't expect true stealth against deliberate review tools like `zsteg`, `stegdetect`, or `stegseek`.
+ For CTFs: always try stegosuite *and* steghide extraction on the same art file; different embedders won't cross-release data.
