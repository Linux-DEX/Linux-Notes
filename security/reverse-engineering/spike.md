# Introduction

+ SPIKE is a script-based protocol fuzzer: you describe protocol messages in a `.spk`/`spike` script and let the engine mutate fields.
+ Famous for finding early 2000s-era server buffer overflows; still a CTF staple for POP3/SMTP/IMAP/HTTP-style labs.
+ Files are written as C-callable spike primitives and driven by the generic fuzzer binaries.
+ Ships `generic_send_tcp`, `generic_send_udp`, and the `libs/` of spike primitives to compose weird requests.

# Commands

1. **Fuzz a TCP service with a spike script:**
```bash
$ generic_send_tcp 192.168.1.10 9999 fuzz.spk 0 0
```
+ Last two args: skip and skip-var counters to resume from a specific test case.

2. **Fuzz a UDP service:**
```bash
$ generic_send_udp 192.168.1.10 9999 fuzz.spk 0 0
```

3. **Example spike script skeleton:**
```
s_readline();
s_string("STAT ");
s_string_variable("0");
```
+ `s_string_variable` marks the field that gets fuzzed payloads with buffer sizes from the default range list.

4. **Resume from a known crashing iteration:**
```bash
$ generic_send_tcp 192.168.1.10 9999 fuzz.spk 33 0
```

## Options

+ `<skip> <skipvar>`: zero-based indices to skip completed test cases when resuming.
+ `s_string_variable`: variable field; expansion includes format-string style and long strings.
+ `s_readstring` / `s_readline`: match server replies before continuing.

## Notes

+ Install on Kali: `apt install spike` (provides `/usr/bin/generic_send_tcp` and pals).
+ Install on Arch: not in repos - clone the SPIKE source and `gcc` build it (`make` in the src dir) after `pacman -S base-devel`.
+ Best used with a vulnerable VM (`VulnServ`, SLmail, vuls-net ports) for practice.
+ Combine with immune debugger/edb on the crash to capture the exact offset for ROP work.
+ The `tools.py` alternative in modern pwntools stacks often replaces SPIKE, but CTF guides still reference these classic commands.
