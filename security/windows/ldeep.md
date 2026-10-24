# Introduction
+ LDEEP is an LDAP enumeration Swiss-army client tuned for Active Directory — one tool to walk users, computers, groups, ACLs, and secrets.
+ Careful, silent auth against the DC; can also do pass-the-hash, Kerberos, anonymous binds, and export what it finds.
+ Useful when BloodHound is too loud but you still need a full map of a domain.

# Commands
1. **Show help / available actions:**
```bash
$ ldeep ldap -h
```

2. **Enumerate users with bind credentials:**
```bash
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 users
```
+ `-d` is the FQDN, `-s` the scheme DC URL (`ldaps://` for secure binds).

3. **List and export groups, computers, and domain controllers:**
```bash
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 groups
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 computers
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 domain_info
```

4. **Pull all password-history / stored secret data for the list of users:**
```bash
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 secrets
```
+ needs elevated privileges — often run as the Domain Admin.

5. **Generic search with a raw LDAP filter:**
```bash
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 search '(adminCount=1)' -b 'DC=corp,DC=local' -t json
```
+ `-b` is the base DN, `-t` the output format.

6. **Other actions worth knowing:**
```bash
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 gmsa-views
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 delegation
$ ldeep ldap -u user -p 'Passw0rd!' -d corp.local -s ldap://192.168.1.5 adcs
```
+ `gmsa-views` dumps gMSA blobs, `delegation` shows unconstrained/constrained/RBCD trusts, `adcs` enumerates the certificate authority.

## Options
+ *-u / -p*  : user and password (add `@domain` to the user for domain auth).
+ *-H*       : NTLM hash instead of a password.
+ *-d*       : fully-qualified domain name (`-k` for Kerberos auth).
+ *-s*       : LDAP(s) server URL — `ldap://dc-ip`, `ldaps://dc-ip`.
+ *search*   : free-form LDAP query; `users` / `groups` / `computers` are canned shortcuts.
+ *-t*       : output format (`json`, `csv`, `out`);
+ *-b*       : LDAP search base DN.

## Notes
+ On Kali: `apt install ldeep`; otherwise `pip install ldeep`.
+ On Arch: `pip install ldeep` (it is actively maintained there) or install via AUR if a package exists.
+ Action names print a full list; try `ldeep ldap all` to dump nearly everything at once.
+ Pair with BloodHound: LDEEP finds the detail that BH simplifies into a graph.
+ `-s ldaps://` avoids exposing cleartext binds on the wire but may need a `--kdc` / cert trust note.
