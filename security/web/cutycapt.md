# Introduction
+ CutyCapt is a small utility that captures a website's rendering into an image file using the WebKit engine.
+ It loads a URL, waits for the page to finish, and writes PNG, JPG, SVG, PDF or other output formats.
+ No browser GUI is needed, so it is handy for scripted screenshot collection of many targets.

# Commands
1. **Capture a site to PNG:**
```bash
$ CutyCapt --url=http://target.com --out=shot.png
```

2. **Output as image format of your choice via =--out-format=:**
```bash
$ CutyCapt --url=http://target.com --out=shot.svg --out-format=svg
```

3. **Wait longer for JS/flash rendering with =--delay=:**
```bash
$ CutyCapt --url=http://target.com --out=shot.png --delay=3000
```

+ `--delay` is in milliseconds, on top of the load wait for lazy page rendering.

4. **Set the viewport width:**
```bash
$ CutyCapt --url=http://target.com --out=shot.png --min-width=1280
```

5. **Batch capture from a shell loop:**
```bash
$ for u in $(cat urls.txt); do CutyCapt --url=$u --out=$(echo $u | sed 's|//|_|;s|/|_|g').png --delay=2000; done
```

# Options
+ *--url=<u>*         : URL to capture (required).
+ *--out=<file>*      : output filename.
+ *--out-format=<f>*  : image type (png, jpg, svg, pdf, ps, bmp, ...).
+ *--min-width=<px>*  : minimum viewport width for the capture.
+ *--min-height=<px>* : minimum viewport height for the capture.
+ *--delay=<ms>*      : extra wait in milliseconds before the shot.
+ *--max-wait=<ms>*   : maximum total wait before forcing the shot.

## Notes
+ On Kali: `apt install cutycapt`.
+ On Arch: `yay -S cutycapt` (AUR); it depends on Qt4/QtWebKit, so it may need an old build environment on current systems.
+ Targets with slow JS can produce blank shots — raise `--delay` or `--max-wait` rather than retrying blindly.
+ For modern replacements, see `security/web/eyewitness.md` (bulk, with reports) or Chrome's own `--headless --screenshot` flag.
