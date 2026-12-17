# Introduction

+ OWASP Mantra is a portable Firefox build for web application security testing.
+ It adds tools to the browser: modify headers, change input strings, replay GET and POST requests, edit cookies, switch between proxies, and control redirects.
+ It is meant for basic web application checks, CTF tasks, and demos in vulnerable lab apps.
+ Mantra is an older project (version 0.9). The browser engine inside it is old.
+ For current web testing, use Burp Suite, ZAP, or Caido, or a current Firefox with its developer tools.
+ Use it only on web applications that you own, or that you have written permission to test.

# How it works

```
 Browser (Mantra)  --->  built-in proxy / tools  --->  target web application
   |                       - header editor
   |                       - request replay (GET/POST)
   |                       - cookie editor
   |                       - proxy switcher
   +--- extensions and add-ons loaded at start
```

+ Mantra runs as a portable Firefox profile. It reads its files from `/usr/share/owasp-mantra-ff/`.
+ The request tools change the data after the browser builds a request and before the request goes to the server.
+ You must set the target scope in the tool or in your head. It is easy to send a request to the wrong host.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install owasp-mantra-ff
```

2. **Start Mantra:**
```bash
$ owasp-mantra-ff
```
+ The launcher starts the portable Firefox build. A profile window may open first. Close it to continue.

3. **Check the installed files:**
```bash
$ ls /usr/share/owasp-mantra-ff/
```
+ The launcher and the extensions live in this folder. The profile data goes in its own profile directory.

4. **Set the proxy for a test:**
+ Open the Mantra tools menu and set the proxy to your local proxy, for example `127.0.0.1:8080` for Burp or ZAP. Then browse to the lab target.
+ Use a separate browser profile for the lab. Do not keep your normal logins in the same profile.

5. **Replay and edit a request:**
+ Open the request replay tool. Change the method, headers, cookies, or body. Send the request and read the response in the same window.

## Options

+ `owasp-mantra-ff` — start the browser with the default profile.
+ The launcher takes the arguments of the portable Firefox build. The exact list is in the launcher and in `/usr/share/owasp-mantra-ff/`.
+ The tool windows and features are in the browser menus, not in command-line flags.

## Notes

+ Kali: `sudo apt install owasp-mantra-ff`. The package needs `xterm`.
+ Arch: Mantra is not in the official repositories. Use a current Firefox build with developer tools, or check the AUR.
+ Mantra includes an old Firefox engine. It does not have current TLS defaults, current JavaScript fixes, or current extension support. Do not use it for general browsing, and do not log into real accounts with it.
+ For current proxy and interception work, use Burp Suite, ZAP, or Caido. See `burpsuite.md`, `zaproxy.md`, and `caido.md` in this folder.
+ For an old proxy tool from the same era, see `paros.md`. For a browser with a current engine plus a proxy, use Firefox with the FoxyProxy extension and a separate profile.
