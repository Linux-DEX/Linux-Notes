# Introduction
+ WebScarab is the OWASP legacy HTTP proxy for intercepting, inspecting and modifying web traffic between a browser and a server.
+ It sits between the browser and the target, letting you drop or rewrite raw HTTP(S) requests before they leave.
+ Its sessionID Analysis plugin is often the reason it's pulled out: it plots session tokens and measures their randomness over time.
+ It is a Java GUI tool, and it's largely superseded by OWASP ZAP (`security/web/zaproxy.md`).

# Commands
1. **Start the WebScarab GUI:**
```bash
$ webscarab
```

2. **Send a single URL through the proxy (default listener on 127.0.0.1:8008):**
```bash
$ curl -x http://127.0.0.1:8008 http://target.com/
```

3. **Run it directly from the jar when no package is installed:**
```bash
$ java -jar webscarab.jar
```

# Options
+ *--help*            : show the Java launcher options available to the jar.
+ *-Xmx<n>*           : run with a larger heap, e.g. `java -Xmx512m -jar webscarab.jar`.
+ *--proxy*           : proxy options (if supported by your build) — otherwise defaults apply.
+ *Listener port*     : 8008 by default; change it from the GUI's proxy settings panel.

## Notes
+ On Kali, `apt install webscarab` worked on older releases; current repos often dropped it, so download the released OWASP jar and run it with `java -jar`.
+ On Arch: `yay -S webscarab` (AUR) or the jar approach above; recent Java versions may need an older JDK.
+ After starting, set your browser's HTTP proxy to `127.0.0.1:8008` and visit the site — every request appears in the GUI for editing or reply.
+ For new work, prefer OWASP ZAP (`security/web/zaproxy.md`) or Burp Suite; WebScarab's last release dates from the 2013 era.
+ It still shines for its sessionID analysis when token quality is being audited.
