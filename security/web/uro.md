# Introduction

+ `uro` cleans a list of URLs before security testing. It does not make HTTP requests.
+ It removes URLs that are not useful for testing:
  - incremental URLs, for example `/page/1/` and `/page/2/`
  - blog posts and other human-written pages, for example `/posts/a-brief-history-of-time`
  - URLs with the same path but different parameter values, for example `/page.php?id=1` and `/page.php?id=2`
  - images, JavaScript, CSS, and other "useless" files
+ A smaller URL list makes crawling and fuzzing faster and removes noise from the output.
+ It is usually used after a URL collector such as `gau`, `waybackurls`, `katana`, or `httpx`.

# How it works

```
 raw URL list  --->  uro  --->  smaller URL list
                      |
                      +-- removes duplicate parameter values
                      +-- removes incremental and human-written content
                      +-- removes files with useless extensions
                      +-- applies your filters (whitelist, blacklist, hasparams, ...)
```

+ `uro` reads the URLs, applies the rules, and prints the kept URLs.
+ It never connects to a target. This makes it safe to run on a URL list offline.
+ With `-o` and an existing output file, `uro` does not overwrite the file. It adds the result to the existing content.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install uro
```

2. **Clean URLs from stdin:**
```bash
$ cat urls.txt | uro
```

3. **Read from a file and write to a file:**
```bash
$ uro -i input.txt -o output.txt
```

4. **Keep only these extensions (whitelist):**
```bash
$ uro -w php asp html < urls.txt
```
+ Extensionless pages such as `/books/1` are still included. To remove them too, add `--filters hasext`.

5. **Remove these extensions (blacklist):**
```bash
$ uro -b jpg png js pdf < urls.txt
```
+ Your blacklist replaces the default "useless" extension list.

6. **Keep only URLs with query parameters:**
```bash
$ cat urls.txt | uro --filters hasparams
```

7. **Combine filters:**
```bash
$ cat urls.txt | uro --filters hasext hasparams
```

8. **Use it after a crawler:**
```bash
$ gau example.com | uro | tee urls-clean.txt
$ katana -u https://example.com -silent | uro --filters hasparams | tee params.txt
```

9. **Show the help:**
```bash
$ uro -h
```

## Filters

+ `hasparams` — keep only URLs with query parameters.
+ `noparams` — keep only URLs without query parameters.
+ `hasext` — keep only URLs with an extension.
+ `noext` — keep only URLs without an extension.
+ `allexts` — do not remove any URL because of its extension (keep `.jpg` and others).
+ `keepcontent` — keep human-written content such as blog posts.
+ `keepslash` — keep the trailing slash.
+ `vuln` — keep only URLs with parameters that are known to be vulnerable.

## Options

+ `-i, --input <file>` — read URLs from this file. Without it, read from stdin.
+ `-o, --output <file>` — write the kept URLs to this file.
+ `-w, --whitelist <ext> ...` — keep only these extensions and extensionless URLs.
+ `-b, --blacklist <ext> ...` — remove these extensions.
+ `-f, --filters <name> ...` — apply the named filters.
+ `-h, --help` — show the help.

## Notes

+ Kali: `sudo apt install uro`.
+ Arch: use the AUR, or `pipx install uro`.
+ The filters `keepcontent` and `allexts` keep more URLs. They are useful when a test needs every path.
+ `uro` removes URLs by pattern. It can remove a page that is in scope. Keep the original URL list and compare the two lists.
+ For a large list, clean it before you open it in a browser or a proxy. The saved time is large.
+ See `ffuf.md`, `feroxbuster.md`, and `gobuster.md` in this folder for the fuzzing step that follows.
