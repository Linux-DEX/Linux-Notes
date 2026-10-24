# Introduction
+ OWASP ZAP (Zed Attack Proxy) is a free, full featured web application scanner and intercepting proxy.
+ It is the successor of the Paros proxy and ships a GUI, an intercepting proxy, a spider, a passive/active scanner, and a headless daemon mode.
+ Ideal for pen testing web apps and web services manually, or running automated quick scans from the command line.

# Commands
1. **Launch the ZAP GUI:**
```bash
$ zaproxy
```

2. **Run a quick headless scan of a URL:**
```bash
$ zap.sh -cmd -quickurl http://target.com -quickout report.html
```

+ `-quickurl` tells ZAP to spider and actively scan the URL; `-quickout` is the HTML report file.

3. **Daemon mode — headless proxy/API server:**
```bash
$ zap.sh -daemon -host 127.0.0.1 -port 8080
```

4. **Point a browser or curl at the proxy (default port 8080):**
```bash
$ curl -x http://127.0.0.1:8080 http://target.com/
```

5. **Different options for the daemon (e.g. session start):**
```bash
$ zap.sh -daemon -session /tmp/zap.session -nosplash
```

# Options
+ *-cmd*                    : run in command line mode (used together with -quickurl).
+ *-quickurl <url>*         : URL to scan in one shot (spider + active scan).
+ *-quickout <file>*        : write the GUI/HTML report to this file.
+ *-daemon*                 : run headless, exposing the ZAP API.
+ *-host <h>* / *-port <p>*  : bind address and port for the daemon/proxy listener.
+ *-session <file>*         : resume/persist a scanning session database.

## Notes
+ On Kali: `apt install zaproxy`.
+ On Arch: `yay -S owasp-zap` (AUR), or grab the cross-platform jar/download from the OWASP site.
+ `zap.sh` is on the path in Kali; the Debian package mainly ships the `zaproxy` wrapper and the zap.sh helper.
+ URLs combined with the API (`zap.sh -daemon` then http://127.0.0.1:8080/UI/) power CI based scans.
+ For report formats other than html, set `-quickout` extension and ZAP picks the matching report engine.
