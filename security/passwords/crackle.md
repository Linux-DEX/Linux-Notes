# Introduction
+ Crackle cracks Bluetooth Low Energy (BLE) pairing by replaying and analysing captured packets.
+ With a captured Just Works pairing it recovers the temporary key (TK) and all session keys.
+ It can then decrypt the exchanged packets into a readable pcap.

# Commands
1. **Crack a BLE pairing from a hci snoop log:**
```bash
$ crackle -i hci_dump.pklg
```
+ Prints any recovered temporary keys (TK) and pairing details.

2. **Write a decrypted packet capture out:**
```bash
$ crackle -i hci_dump.pklg -o decrypted.pcap
```
+ `-o` produces a pcap with the encrypted traffic decrypted for Wireshark.

3. **Force a Just Works (all-zero) TK attack:**
```bash
$ crackle -i hci_dump.pklg --crack
```
+ `--crack` performs the brute-force/dictionary recovery against the pairing.

4. **Decrypt with a known TK:**
```bash
$ crackle -i hci_dump.pklg --tk 00:11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff -o out.pcap
```
+ `--tk` supplies a key you already have to skip the cracking step.

## Options
+ *-i <file>*   : Input capture in .pklg (Android HCI snoop) or pcap format.
+ *-o <file>*   : Output the decrypted pcap.
+ *--crack*    : Attempt the TK brute force/dictionary recovery.
+ *--tk <key>* : Provide a known 16-byte temporary key directly.
+ *-v*         : Extra verbose diagnostics.

## Notes
+ On Kali: `apt install crackle` (Kali repo).
+ On Arch: `yay -S crackle` (install via AUR).
+ Capture BLE HCI logs with Android's "Enable Bluetooth HCI snoop log" developer option then btsnoopHci.log.
+ Works only for legacy BLE pairing (Just Works / Short Passkey); modern LE Secure Connections are not crackable this way.
+ Open the decrypted output in Wireshark and filter with `btatt || btsmp` to inspect traffic.
