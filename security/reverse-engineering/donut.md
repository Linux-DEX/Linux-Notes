# Introduction

+ donut converts EXE/DLL (.NET assemblies), VBS/JS files, and Windows payloads into position-independent shellcode.
+ Designed for in-memory loading: the output runs from a loader stub in formats such as `.bin`, `.exe`, `.py`, or base64.
+ Common name in red-team shells because the loader sidesteps on-disk scanning and scratching text is simple.
+ Not limited to Windows: the generator is cross-platform and the output just needs a compatible loader.

# Commands

1. **Convert a .NET assembly into shellcode:**
```bash
$ donut -o payload.bin payload.exe
```

2. **Force .NET 4 runtime and add anti-analysis tricks:**
```bash
$ donut -o payload.bin -r 4 -e 3 payload.exe
```

3. **Base64 output piped into a loader script:**
```bash
$ donut -f base64 -o payload.b64 payload.exe
```

4. **Convert an inline JavaScript file to shellcode:**
```bash
$ donut -o js.bin script.js
```

## Options

+ `-o <file>`: output filename for the shellcode blob.
+ `-f <fmt>`: output format (`raw`, `base64`, `c`, `ruby`, `python`, `exe`...).
+ `-r <ver>`: requested .NET runtime version.
+ `-e <level>`: entropy/encryption level to resist static analysis.

## Notes

+ Install on Kali: `apt install donut`.
+ Install on Arch: `yay -S donut-git` from the AUR, or build from the upstream GitHub repo.
+ The generated stub is x64 by default; use `-a 1` to target 32-bit hosts.
+ Pair the blob with a memory loader (python `_winapi` / `C` stub) to test execution in your own lab.
+ Donut is heavily flagged by EDR in real engagements - it's for labs and authorized use.
