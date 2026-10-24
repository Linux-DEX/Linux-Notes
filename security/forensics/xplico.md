# Introduction
+ XPlico is a network forensic analysis tool (NFAT): it decodes pcap captures into structured evidence.
+ It reconstructs emails (POP3, SMTP, IMAP), HTTP files and images, VoIP, DNS and more from a capture.
+ It runs as a web application served on localhost:9876 with a case/session evidence model.
+ Decoding happens server-side: you upload or point it at a pcap and browse the results by protocol.

# Commands
1. **Start the XPlico services (web UI + decoders):**
```bash
$ sudo xplico-start
```
+ Fires up the web server and backend; use xplico-stop to shut it down.

2. **Open the web interface:**
```bash
$ xdg-open http://localhost:9876
```

Typical workflow in the GUI:
+ Log in (default admin/password xplico — change it), create a case, then a session inside it.
+ Upload the pcap into the session and let the decoders run; results appear in tabs per protocol.
+ HTTP objects, images and mail are browsable/downloadable; every artifact is listed with its session.
+ Results persist per case, so multiple pcaps can be correlated inside one investigation.

## Options
+ The CLI stops at starting/stopping the services; all decoding and artifact browsing happens in the web UI.

## Notes
+ On Kali: `apt install xplico`.
+ On Arch: install via AUR (`yay -S xplico`).
+ Parse copies of the pcap, not the original evidence file.
+ For packet-level detail use Wireshark (security/network/wireshark.md); XPlico is for artifact extraction, not hex-level analysis.
+ Large uploaded pcaps can take a while to decode; keep the case output on a roomy partition.
