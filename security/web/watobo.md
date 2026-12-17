# Introduction

+ WATOBO (Web Application Toolbox) is a semi-automated web application security scanner.
+ It works as a local web proxy. You browse through it, and it records requests and responses.
+ It has passive and active checks for common web issues. It has an interceptor, a scope setting, and a scanner with a policy file.
+ WATOBO is written in Ruby with a GUI (FXRuby). It is made for (semi-automated) web application security audits.
+ It is an old tool. For current work, use ZAP, Burp Suite, or Caido.
+ Use it only on web applications that you own, or that you have written permission to test.

# How it works

```
 Browser  --- local proxy --->  WATOBO (scanner + interceptor)  --->  target web application
   |                               |
   |                               +-- passive checks on each request/response
   |                               +-- active modules from the scan policy
   |                               +-- scope file and session data in /usr/share/watobo/config
   |
   +-- trust the WATOBO certificate for HTTPS sites
```

+ You set the browser proxy to the WATOBO listener address and port (shown in the tool).
+ WATOBO starts its Ruby modules from `/usr/share/watobo/modules/`. Some optional modules may fail to load (the startup log shows a warning). That does not stop the main GUI.
+ The scan policy file in `/usr/share/watobo/config/scan_policy.yml` decides which active checks run.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install watobo
```
+ The package needs Ruby, FXRuby, bundler, and several Ruby libraries.

2. **Start WATOBO:**
```bash
$ watobo
```
+ A terminal log appears, then the GUI window. Loading FXRuby takes a few seconds.

3. **Start from the desktop menu:**
+ Open the Kali menu and start WATOBO from the **Web Application Analysis** group.
+ The menu entry uses the same `watobo` command.

4. **Set the browser proxy:**
+ In WATOBO, open the proxy settings and read the local listener host and port.
+ In the test browser (or an interception extension), set the HTTP and HTTPS proxy to that host and port.
+ For HTTPS, import the WATOBO CA certificate into the test browser profile.

5. **Set the scope before you browse:**
+ Add the target host to the scope. WATOBO ignores traffic outside the scope.
+ Use a separate browser profile. Do not mix client sessions.

6. **Run an active scan:**
+ Select a request or a site in the scan window. Choose the modules and the scan policy. Start the scan and review each result by hand.

## Options

+ `watobo` — start the GUI.
+ WATOBO has no server mode or scan flags for the command line. The tools live in the GUI and in the files under `/usr/share/watobo/`.
+ Config files: `/usr/share/watobo/config/` (general, proxy, scope, scan policy).
+ Modules: `/usr/share/watobo/modules/active/` and `/usr/share/watobo/modules/passive/`.

## Notes

+ Kali: `sudo apt install watobo`.
+ Arch: WATOBO is not in the official repositories. Use the upstream source or check the AUR.
+ WATOBO is an old Ruby application. The current FXRuby and Ruby versions can show warnings during module load. Read the startup log.
+ Active scan modules can change data on the target (form posts, deletes, file uploads). Set the scope and review the module list first.
+ Some results are false positives. Confirm each finding with a small manual request.
+ For current GUI proxies and scanners, see `zaproxy.md`, `burpsuite.md`, and `caido.md`. For an old lightweight proxy, see `paros.md`. For a browser-based old tool, see `owasp-mantra-ff.md`.
