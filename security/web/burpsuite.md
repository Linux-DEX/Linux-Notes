# Introduction

+ Burp Suite is a Java-based GUI platform for web application security testing.
+ It works as an intercepting proxy, sitting between your browser and the target server.
+ Core modules: Proxy (intercept/edit traffic), Repeater (resend requests), Intruder (fuzz/brute force), Decoder, Comparer, Extender.
+ Pro edition adds an automated Scanner for passive and active vulnerability checks.

# Commands

1. **Launch Burp Suite:**
```bash
$ burpsuite
```
+ On Kali it may also appear in the menu under *Web Application Analysis*.

2. **Start from the project/CLI launcher (community/pro JAR):**
```bash
$ java -jar burpsuite_pro.jar
```

3. **Set the browser proxy to Burp:** point HTTP and HTTPS proxy at `127.0.0.1:8080` (default listener).
```bash
$ firefox --proxy-server=127.0.0.1:8080
```

4. **Install Burp's CA certificate to intercept HTTPS:** browse to `http://burp` while proxied, then download and import `cacert.der` into your browser/user store.
```bash
$ curl -x http://127.0.0.1:8080 http://burp/cert -o burp-ca.der
```

5. **Send a request to Repeater/Intruder:** right-click any intercepted request and choose "Send to Repeater" / "Send to Intruder".

## Options

+ Proxy tab: toggle **Intercept on/off**, view **HTTP history**, and set match/replace rules.
+ Replacement of `127.0.0.1:8080`: use **Proxy -> Options -> Proxy Listeners** to change port or bind `0.0.0.0` for LAN testing.
+ Find a request in Repeater quickly: in history, `Ctrl+R` sends, then switch to Repeater with `Ctrl+Shift+R`.

## Notes

+ For HTTPS interception you must trust Burp's CA, otherwise every site errors with certificate warnings.
+ Use **proxy scope** (Target -> Scope) so Intruder/Scanner only touch hosts you are authorized to test.
+ Mobile testing: set phone proxy to your machine's IP and port 8080; install the same CA cert.
+ Kali: `apt install burpsuite` (community) or `apt install burpsuite-pro`.
+ Arch: `yay -S burpsuite` (AUR package) or run the official installer from portswigger.net.
