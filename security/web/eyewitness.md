# Introduction
+ EyeWitness takes screenshots of URL lists, web applications, and their HTTP headers, plus useful default credential info.
+ Instead of a text report, you get a browsable HTML report with images — much faster visual triage of a large attack surface.
+ Works on Linux (Kali) with Python and Chrome/Chromium/Firefox, plus `-x` nmap XML input for a flow from a parsed scan.

# Commands
1. **Screenshot every URL in a list:**
```bash
$ eyewitness --web -f urls.txt
```

2. **Output everything into a named directory with =-d=:**
```bash
$ eyewitness --web -f urls.txt -d output-dir/
```

3. **Tweak the per-request timeout with =--timeout=:**
```bash
$ eyewitness --web -f urls.txt --timeout 15
```

4. **Headless rendering with Chrome:**
```bash
$ eyewitness --web -f urls.txt --headless
```

5. **Resume/re-run with a continuation script:**
```bash
$ eyewitness --resume resume.jump
```

+ `--resume` takes the file EyeWitness generates when a run is interrupted.

# Options
+ *--web*           : screenshot websites (the mode flag for HTTP targets).
+ *-f <file>*       : input file with one URL (or IP:port) per line.
+ *-d <dir>*        : directory for the output report and screenshots.
+ *--timeout <s>*   : seconds to wait per target.
+ *--headless*      : use Chrome headless (no window) for the screenshots.
+ *-t <n>*          : concurrent threads for faster page capture.
+ *--resume <file>* : continue a previous interrupted run.

## Notes
+ On Kali: `apt install eyewitness`.
+ On Arch: `yay -S eyewitness` (AUR); it needs Chrome/Chromium/Firefox plus a few Python deps installed.
+ Always set `-d` with an output directory so screenshots and the report land where you want them.
+ Long runs with `-f` benefit from `-t 10` and `--timeout`; slow hosts that hang will crawl otherwise.
+ Great pipeline: `subfinder | httpx > urls.txt` then screenshot them in bulk with `--web -f`.
