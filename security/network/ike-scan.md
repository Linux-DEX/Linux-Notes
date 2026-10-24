# Introduction

- **ike-scan** discovers, fingerprints, and probes hosts running IKE (Internet Key Exchange) — the handshake protocol used by IPSec VPNs.
- It sends crafted IKE Phase-1 packets and analyzes Vendor ID payloads to identify the VPN vendor (Cisco, Checkpoint, Fortinet, Shrew, etc.).
- Critical first step when a target has UDP/500 or UDP/4500 open but you cannot tell the VPN type.
- Combined with IKE aggressive-mode disclosure, leaked PSK hashes can be cracked offline (hashcat mode 540 for IKEv1 PSK).

# Commands

1. **Basic IKE discovery on a target:**
```bash
$ ike-scan target.com
```

2. **Fingerprint vendors and show known transforms:**
```bash
$ sudo ike-scan --showbackoff target.com
```
+ `--showbackoff` extrapolates return times and displays backoff fingerprint tables against a known vendor list.

3. **Scan a whole subnet for IKE responders:**
```bash
$ sudo ike-scan 10.10.0.0/24
```

4. **Try aggressive mode (faster disclosure of identities/PSK hash):**
```bash
$ sudo ike-scan --aggressive --id=intranet.target.com target.com
```

5. **Force specific transforms:**
```bash
$ sudo ike-scan --trans=5,1,1,2 target.com
```

## Options

+ `--showbackoff` — extrapolate backoff timing to fingerprint vendor.
+ `--aggressive` — IKEv1 aggressive mode probing.
+ `--trans=ENC,AUTH,HASH,GROUP` — try specific IKE transform set.
+ `--id=IDENT` — Vendor ID string for aggressive-mode identity.
+ `-M` — multiline output showing all Vendor IDs nicely.

## Notes

- Install (Kali): `apt install ike-scan` (preinstalled).
- Install (Arch): `pacman -S ike-scan` (community repo).
- Requires `sudo` — needs to craft raw UDP packets.
- Aggressive-mode leaks PSK hashes → feed to `hashcat -m 540` or `psk-crack` (bundled with ike-scan).
- Vendor IDs are extracted automatically; read them for straight-out fingerprinting without --showbackoff.
- Combine with `nmap -sU --script ike-version` for confirmation.
