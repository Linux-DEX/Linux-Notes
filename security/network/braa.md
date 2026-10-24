# Introduction

- **braa** is an ultra-fast SNMP v1/v2c mass scanner/walker — can process dozens or hundreds of hosts concurrently in one process.
- Like a "snmpwalk on steroids": you give it a list of `{community}@{host}:{oid}` queries and it fans out with its own async SNMP stack.
- Perfect for broad sweeps across a /16 or for pulling the SAME OIDs from hundreds of devices quickly.
- Read/write-capable: can also SET OIDs, which makes it handy for "change something on many devices" scenarios (with care!).

# Commands

1. **Walk a whole subnet for `.1.3.6.*` (system-ish OIDs):**
```bash
$ braa public@192.168.1.0/24:.1.3.6.*
```
+ Prefix `public@` sets the community string for the range.

2. **Query a specific OID on one host:**
```bash
$ braa public@192.168.1.5:1.3.6.1.2.1.1.5.0
```

3. **Multiple communities / mixed queries on one line:**
```bash
$ braa public@192.168.1.0/24:.1.3.6.1.2.1 private@192.168.1.0/24:.1.3.6.1.2.1.25
```

4. **Write (SET) an OID — confirm you own the device first!**
```bash
$ braa private@192.168.1.5:1.3.6.1.4.1.9.2.1.3.0=s'Router-Name'
```

## Options

+ Query syntax: `community@host/oid` (old form `community@host:oid` also works).
+ `-t TIMEOUT` — per-query timeout (default 3s).
+ `-r RETRIES` — packets per query retry count.
+ `-n` — number of concurrent parallel connections (tune with care).
+ `-o` — number of OIDs bundled into one request packet (speed knob).
+ `-q` — quiet mode (hide progress).

## Notes

- Install (Kali): `apt install braa` (preinstalled).
- Install (Arch): `pacman -S braa` (community repo).
- Requires a working community string first — run `onesixtyone` or `snmp-check -d` brute force before.
- Output is net-snmp-ish but raw OIDs; visualized better by piping into a file then parsing.
- Writable OIDs can brick routers/switches — never SET an OID unless it's your own lab.
- Network gear (Cisco/Debian SNMP agents) responds well; many hardened hosts simply stay silent.
