# Introduction

+ Tookie is a Python OSINT CLI tool that finds public info about a given username, e-mail, phone number or domain
+ It checks across a large set of (sometimes experimental) platform URLs and reports where the handle exists
+ Somewhat like Sherlock, with a lighter/simpler CLI; useful for quick username-enumeration sweeps

# Commands

1. **Show help and available modes:**
```bash
$ tookie --help
```

2. **Look up a username across supported sites:**
```bash
$ tookie -u somename
```

3. **Verbose mode to see which sites fail vs. match:**
```bash
$ tookie -u somename -v
```

# Notes

+ Not packaged: clone the GitHub repo, then `pip install -r requirements.txt`
+ Arch: `yay -S tookie` (AUR, community maintained)
+ Experimental site lists rot constantly — a "not found" result is not proof of absence; cross-check with Sherlock
+ Run from VPN and after updating the repo, since site URLs silently break
