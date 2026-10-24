# Introduction
+ SIPcrack is a pair of tools for auditing SIP digest authentication: `sipdump` extracts the auth challenge, `sipcrack` cracks it.
+ Works on SIP traffic captured to a pcap file (VoIP registration or call setup).
+ The digest scheme is MD5-based, so cracking is often feasible with a decent wordlist.

# Commands
1. **Run sipdump to extract SIP digest auth challenges from a capture:**
```bash
$ sipdump -p cap.txt capture.pcap
```
+ `-p` writes the challenge login file, followed by the input pcap.

2. **Crack the extracted login file with a wordlist:**
```bash
$ sipcrack -w list.txt dump.txt
```
+ Both a login dump file and a wordlist are required; outputs the plaintext password on success.

3. **Entering/using the challenge interactively:**
```bash
$ sipcrack dump.txt
```
+ Starts the interactive mode where you may tweak challenge values with `-p`.

4. **Tweak the mode of an attack (change to an alternate password field):**
```bash
$ sipcrack -w list.txt -p dump.txt
```
+ See `sipcrack --help` for the exact interactive prompts.

## Options
+ *-w <file>*   : Wordlist of candidate passwords for sipcrack.
+ *-p <file>*   : Output/input login-dump file (sipdump `-p`; sipcrack `-p` to adjust).
+ *-v*          : Verbose progress.
+ *--help*      : Program help.

## Notes
+ On Kali: `apt install sipcrack` (Kali repo; ships both sipdump and sipcrack).
+ On Arch: `yay -S sipcrack` (install via AUR).
+ A simple tip: capture with `tcpdump` or Wireshark and reuse the pcap with sipdump later.
+ MD5 digest is legacy - modern deployments should use TLS-protected SIP or SIPS.
+ Crack more flexibly by exporting the login file to john via `john --format=SIP` alternatives.
