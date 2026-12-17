# Introduction

+ `bloodhound-ce-python` is the Python data collector (ingestor) for BloodHound Community Edition (CE).
+ It is based on Impacket. It collects Active Directory data from a domain controller and writes JSON for BloodHound.
+ It is the CE version of `bloodhound-python`. The two are separate packages.
+ Use `bloodhound-ce-python` only with BloodHound CE. For legacy BloodHound (4.3.1 and older), use the `bloodhound-python` package.
+ The collector supports password, NTLM hash, Kerberos ticket, and AES key authentication.

# How it works

```
 Linux host (bloodhound-ce-python)              Domain controller
        |  LDAP / LDAPS, SMB, DNS                     |
        |-------------------------------------------->|
        |  <---------- directory objects -------------|
        |
        v
   JSON files (or one .zip)  ---->  BloodHound CE UI (Upload File)
```

+ The tool connects to the domain controller as the user you give. It reads users, groups, computers, sessions, ACLs, trusts, and other objects.
+ The collection method controls how much data it asks for and how much noise it makes.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install bloodhound-ce-python
```

2. **Collect all default data with a password:**
```bash
$ bloodhound-ce-python -u user -p 'PASSW0RD!' -d corp.local -ns 192.168.1.5 -c All
```
+ `-ns` is the DNS or domain controller IP. Use it when the system DNS does not know the domain.

3. **Collect only the domain data (quietest full collection):**
```bash
$ bloodhound-ce-python -u user -p 'PASSW0RD!' -d corp.local -ns 192.168.1.5 -c DCOnly
```

4. **Compress the output into one zip file:**
```bash
$ bloodhound-ce-python -u user -p 'PASSW0RD!' -d corp.local -ns 192.168.1.5 -c All --zip
```
+ Upload the zip file to BloodHound CE with **Administration -> Data Collection -> Upload File**.

5. **Add a prefix to the output file names:**
```bash
$ bloodhound-ce-python -u user -p 'PASSW0RD!' -d corp.local -c All -op host1
```

6. **Use an NTLM hash instead of a password:**
```bash
$ bloodhound-ce-python -u user --hashes 'LMHASH:NTHASH' -d corp.local -ns 192.168.1.5 -c All
```

7. **Use an existing Kerberos ccache:**
```bash
$ bloodhound-ce-python -u user -k --no-pass -d corp.local -c All
```

8. **Collect over LDAPS:**
```bash
$ bloodhound-ce-python -u user -p 'PASSW0RD!' -d corp.local -ns dc.corp.local --use-ldaps -c All
```

## Options

+ `-u, --username <name>` — the user name. The form `user@domain` is also accepted.
+ `-p, --password <password>` — the password.
+ `--hashes <LM:NT>` — use NTLM hashes.
+ `-k, --kerberos` — use a Kerberos ccache file.
+ `--aesKey <hex>` — use an AES 128-bit or 256-bit Kerberos key.
+ `-d, --domain <domain>` — the domain to query.
+ `-c, --collectionmethod <list>` — methods separated by commas: `Group`, `LocalAdmin`, `Session`, `Trusts`, `Default`, `DCOnly`, `DCOM`, `RDP`, `PSRemote`, `LoggedOn`, `Container`, `ObjectProps`, `ACL`, `All`. The default is `Default`.
+ `-ns, --nameserver <ip>` — use this DNS server for the queries.
+ `--dns-tcp` — use TCP for DNS queries instead of UDP.
+ `-dc <host>` / `-gc <host>` — query this domain controller or global catalog.
+ `-w <n>` — number of workers for computer enumeration. The default is 10.
+ `--zip` — compress the JSON files into a zip file.
+ `--use-ldaps` — use LDAP over TLS on port 636.
+ `-op, --outputprefix <name>` — add this text to the front of output file names.
+ `--exclude-dcs` — skip domain controllers during computer enumeration.

## Notes

+ Kali: `sudo apt install bloodhound-ce-python`. Run `bloodhound-ce-python -h` for the full option list.
+ Arch: use `pipx install bloodhound-ce-python`, or check the AUR.
+ `-c All` is loud. It creates many logon events and LDAP queries on the domain controller. Use `-c DCOnly` when you want less noise.
+ A Kerberos ticket caches the identity. Use a ticket from the user that you are authorized to use.
+ The tool only reads directory data. It does not change objects.
+ After the upload, open the BloodHound UI and search for the collected domain. New nodes appear after the upload is complete.
