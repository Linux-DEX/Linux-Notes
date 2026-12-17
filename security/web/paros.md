# Introduction

+ Paros is a lightweight web application proxy for testing. It is written in Java.
+ It sits between the browser and the target. It records requests and responses, and lets you intercept and change them.
+ It also has a spider and a vulnerability scan feature.
+ Paros is an old tool. OWASP ZAP started as a fork of Paros. For current work, use ZAP, Burp Suite, or Caido.
+ Paros is still useful for a simple interception demo on a system with Java.
+ Use it only on web applications that you own, or that you have written permission to test.

# How it works

```
 Browser  --- HTTP(S) proxy --->  Paros (local listener)  --->  target web application
   |                                  |
   |                                  +-- history of requests and responses
   |                                  +-- intercept: change a request before it is sent
   |                                  +-- spider: find links and pages
   |                                  +-- scan: active checks with a saved policy
   |
   +-- trust the Paros CA certificate for HTTPS sites
```

+ Set the browser proxy to the local Paros listener. The port is shown in the Paros options.
+ For HTTPS, install the Paros CA certificate in the browser. Without it, the browser shows a certificate warning.
+ The tool stores its history in memory for the current session. Save the session file if you need to continue later.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install paros
```
+ The package needs a Java runtime (`default-jre`) and `java-wrappers`.

2. **Start the GUI:**
```bash
$ paros
```

3. **Start the GUI from the jar file:**
```bash
$ java -jar /usr/share/paros/paros.jar
```

4. **Show the command-line help:**
```bash
$ java -jar /usr/share/paros/paros.jar -h
```

5. **Run the spider from the command line:**
```bash
$ java -jar /usr/share/paros/paros.jar -newsession /tmp/paros-session -spider -seed http://lab.example.com
```
+ `-seed` adds start URLs to the spider. `-newsession` opens a new session file.

6. **Run a scan with a saved policy:**
```bash
$ java -jar /usr/share/paros/paros.jar -newsession /tmp/paros-session -scan
```
+ The scan uses the policy that you saved in the GUI.

7. **Write the last scan report to a file:**
```bash
$ java -jar /usr/share/paros/paros.jar -last_scan_report /tmp/paros-report.txt
```

## Options

+ `-spider` — run the spider.
+ `-seed <URL> ...` — add seed URLs to the spider.
+ `-scan` — run a vulnerability scan with the saved policy.
+ `-newsession <file>` — use a new session file.
+ `-last_scan_report <file>` — write the last scan report to this file.
+ `-h` / `-help` — show the command-line help.

## Notes

+ Kali: `sudo apt install paros`.
+ Arch: Paros is not in the official repositories. Use the jar from the upstream site, or check the AUR.
+ Paros is unmaintained. It uses old TLS and old Java libraries. Use it only in a lab.
+ For HTTPS interception, install the Paros CA certificate in the test browser only. Remove it when the test ends.
+ The GUI has the main tools: **Sites**, **Spider**, **Scanner**, **History**, and **Options**. Use **Tools -> Options -> Local proxy** to see or change the listener port.
+ Default scan rules can produce false positives. Check each finding by hand with a small request before you report it.
+ For current work, see `zaproxy.md`, `burpsuite.md`, or `caido.md`. For an older browser tool from the same era, see `owasp-mantra-ff.md`.
