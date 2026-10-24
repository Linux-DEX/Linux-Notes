# Introduction
+ creddump7 is a Python toolset that extracts cached domain credentials, LSA secrets, and password hashes from Windows registry hives.
+ Works entirely offline on `SYSTEM`, `SECURITY`, and `SAM` hive files pulled from a machine's disk — Windows NT / 2k / XP / Vista era.
+ Same family as pwdump behavior — takes the registry data `pwdump` reads live and parses it after the fact.

# Commands
1. **List the available modules:**
```bash
$ creddump7
```

2. **Extract cached domain logon hashes (mscash / mscash2):**
```bash
$ creddump7 pwdump SYSTEM-file SECURITY-file > cached.txt
```
+ `pwdump` here prints NTLM hashes plus the cached domain hashes from the hive pair.

3. **Dump and print LSA secrets (service passwords, cached creds, auto-logon):**
```bash
$ creddump7 lsasecrets SYSTEM-file SECURITY-file
```

4. **Get the active local password hashes from the SAM hive:**
```bash
$ creddump7 cachedump SYSTEM-file SECURITY-file
$ creddump7 credsdump -k -s SYSTEM-file SECURITY-file > secrets.txt
```

5. **Crack the cached credentials:**
```bash
$ hashcat -m 2100 cached /usr/share/wordlists/rockyou.txt
```
+ mode 2100 = DCC1 (2008 and earlier), mode 2400 = DCC2 stored in the same hives.

## Options
+ *pwdump*    : module echoing Windows native / cached hashes from the specified hive files.
+ *cachedump* : merged cached-and-local password dump module.
+ *lsasecrets* / *credsdump* : decrypt and print LSA secret blobs (via RC4 / AES key from SYSTEM).
+ *-k*        : search for known / common crypto key material inside the hard-coded tables.
+ *-s*        : print the dissected secrets (LSA secrets as readable text).

## Notes
+ On Kali: sometimes shipped as `apt install creddump7`; if absent, `pip install` from github.com/moyix/creddump7 (Python2 era — may need a small patch for py3, or use impacket-secretsdump instead).
+ On Arch: install via AUR (search `creddump`), or run from the git clone.
+ You need the `SYSTEM` (bootkey) plus `SECURITY` hives for anything beyond `pwdump`/SAM-only parsing.
+ Modern replacement: `secretsdump.py -system SYSTEM -security SECURITY -sam SAM LOCAL`.
+ LSA secrets frequently hold service-account passwords and VPN / task data — check them before they expire.
