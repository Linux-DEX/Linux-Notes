# Introduction

+ HTTrack is an offline website copier — it recursively downloads a site's pages, assets, and rewrites internal links so the copy browses locally.
+ Useful for offline review of a target (JS, exposed comments, directory listings) before testing, or archiving sites.
+ Runs from a simple CLI (`httrack`) or via bundled WinHTTrack/WebHTTrack GUIs.
+ Multithreaded, resumable, and configurable through a rich set of command-line switches.

# Commands

1. **Mirror a site into a new directory:**
```bash
$ httrack "http://example.com" -O /tmp/site
```
+ `-O` sets the output path — a `example.com` subfolder plus the log file live there.

2. **Mirror with a specific user agent and quiet, no-prompt run:**
```bash
$ httrack "http://example.com" -O /tmp/site -%u "Mozilla/5.0" -q
```

3. **Limit the mirror to the target domain (block any external host):**
```bash
$ httrack "http://example.com" -O /tmp/root "-*example.com*"
```

4. **Resume a partially-completed download:**
```bash
$ httrack --continue
```
+ Re-run inside the existing working directory to pick up a interrupted mirror.

5. **Mirror only raw assets, no HTML pages:**
```bash
$ httrack "http://example.com" -O /tmp/assets "*.js" "*.css" "*.png"
```
+ Filters can also exclude: `-O /tmp/site "-*admin*"` skips admin pages.

## Options

+ `-O <path>` — required: output directory (sandwich `path/path` syntax means "spider path/cache path").
+ `-*host*` (in quotes) — filter URLs: exclude everything matching a pattern.
+ `%-n` — disable the filter-to-default behavior in tricky cases; `+*.example.com/*` — include patterns.
+ `-q` — quiet, automated mode (don't prompt for any wizard input).
+ `-r2` — recurse up to 2 links deep; `-i` — reset cache.

## Notes

+ Always put URL filters in quotes — else your shell glob-bangs the `*` characters.
+ Sites heavy on JS rendering (SPA) don't mirror well — the HTML copy will mostly be empty; use `wget --mirror` or a headless browser instead.
+ Check `hts-log.txt` and `ht/index.dos` for errors after any mirror run.
+ Kali: `apt install httrack`.
+ Arch: `pacman -S httrack` (official repos).
