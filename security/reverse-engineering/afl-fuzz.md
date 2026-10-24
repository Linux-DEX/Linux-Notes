# Introduction

+ AFL++ is the leading coverage-guided grey-box fuzzer - it mutates inputs while tracking edge coverage to find new paths.
+ Requires instrumented binaries (afl-clang-fast, afl-gcc, or latency/emulation modes like qemu and unicorn).
+ Interoperates with crackme-style parsers and network services via file-input or `@@`
+ Crashes found by AFL are directly triageable in gdb + GEF for further exploit dev.

# Commands

1. **Instrument the target (recompile with AFL):**
```bash
$ AFL_USE_ASAN=1 afl-clang-fast -o target target.c
```

2. **Seed the input directory and start fuzzing:**
```bash
$ mkdir in && echo "id=1;name=test" > in/seed1
$ AFL_SKIP_CPUFREQ=1 afl-fuzz -i in -o out -- ./target @@
```

3. **Fuzz a target that patches the filename in `@@`:**
+ Every generated file lands at `@@`, and the parser runs against it.

4. **Fuzz a hosted net service with libAFL/shared mem (advanced):**
```bash
$ AFL_SKIP_CPUFREQ=1 afl-fuzz -i in -o out -- ./server -p 1337
```
+ For tcp apps prefer the persistence/harness mode documented with AFL++ for speed.

5. **Triage crashes found:**
```bash
$ gdb -q ./out/crashes/id:000000<addr> --ex run --ex bt
```

## Options

+ `-i <dir>`: seed input directory.
+ `-o <dir>`: output (findings, crashes, queued inputs and stats).
+ `@@`: the placeholder replaced by the generated test file name.
+ `AFL_SKIP_CPUFREQ=1`: bypass the CPU frequency sanity check.
+ `AFL_USE_ASAN=1`: compile with AddressSanitizer for memory errors.

## Notes

+ Install on Kali: `apt install afl++`.
+ Install on Arch: `pacman -S afl++`.
+ Writes a LOT of temp data: fuzz on dedicated storage or SSD, and aim for 50+ GB free on big jobs.
+ Persistent-mode (`afl-forkserver`) targets process 10-100x faster - rework apps around `__AFL_FUZZ_INIT` macros.
+ Set `AFL_SKIP_CPUFREQ=1` and `AFL_I_DONT_CARE_ABOUT_MISSING_CRASHES=1` only for lab runs, after you've confirmed stability otherwise.
