# Introduction
+ The Social-Engineer Toolkit (SET / `setoolkit`) is an open-source penetration testing framework designed around social engineering attacks (by TrustedSec, David Kennedy).
+ It bundles spear-phishing, malicious payload creation, fake USB / Java applet attacks, credential harvesters and a full fake website clone mode.
+ Works together with Metasploit (payloads and meterpreter handlers) and creates payloads for Windows, Linux, macOS (Office macros, shellcode, exe, etc.)

## Basic Syntax
```bash
$ sudo setoolkit
```

## Commands
1. **Start social engineering toolkit:**
```bash
$ sudo setoolkit
```

2. **Layout of setoolkit menu:**
```text
1) Social-Engineering Attacks
2) Penetration Testing (Fast-Track)
3) Third Party Modules
4) Update the Social-Engineer Toolkit
5) Update SET configuration
6) Help, Credits, and About
```

3. **Popular workflow — Credential Harvester Attack:**
```text
1) Social-Engineering Attacks
2) Website Attack Vectors
3) Credential Harvester Attack Method
2) Site Cloner
```

- enter your own IP, the target site URL, and share `http://<your-ip>` in a phishing email — the kit posts credentials to your log when clicked.
- view credentials in `/var/set/log/` or open the listener port.

4. **Spear-Phishing Attack Vectors:**
```text
1) Social-Engineering Attacks
1) Spear-Phishing Attack Vectors
```

- generates a malicious attachment (PDF, macro doc, etc.) and sends it with an in-built or external SMTP server.

5. **Create a Payload and Listener (Meterpreter):**
```text
1) Social-Engineering Attacks
4) Create a Payload and Listener
```

- generates shellcode/msfvenom payloads and starts a Metasploit handler automatically.

6. **Mass mailer module to send the phishing email:**
```text
1) Social-Engineering Attacks
5) Mass Mailer Attack
```

## Notes
+ This is strictly a tool for local labs and authorized engagements (client consent).
+ Needs root and Metasploit installed for most payload/listener menus.
+ Linux install on Arch/BlackArch via `yay -S set`; on Kali, `apt install set`.
