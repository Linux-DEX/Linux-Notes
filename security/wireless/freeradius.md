# Introduction

+ FreeRADIUS is a high-performance RADIUS server. RADIUS does Authentication, Authorization, and Accounting (AAA).
+ It supports many EAP types (TLS, PEAP, TTLS, EAP-MD5), local users, SQL, LDAP, Kerberos, PAM, and policy rules.
+ In a security test, FreeRADIUS is the server side of a WPA2/WPA3-Enterprise (802.1X) lab and of other RADIUS-based systems (VPN, switch login, Wi-Fi).
+ FreeRADIUS is not an attack tool. It is the legitimate server that you configure to test clients, certificates, and policies.
+ For the patched variant that logs inner enterprise credentials on a rogue AP, see `freeradius-wpe.md` in this folder.

# How it works

```
 Supplicant (laptop / phone)        Authenticator (AP / switch)          RADIUS server
        |  EAP over 802.1X                  |                                   |
        |---------------------------------->|                                   |
        |                                   |  RADIUS Access-Request            |
        |                                   |---------------------------------->|
        |                                   |<----------------------------------|
        |                                   |  Access-Challenge / Accept / Reject
        |<----------------------------------|                                   |
```

+ The access point (authenticator) asks the RADIUS server to check the identity of the client.
+ FreeRADIUS reads its config from `/etc/freeradius/3.0/` on Kali/Debian.
+ The main config files are `radiusd.conf`, `clients.conf`, `users`, `mods-enabled/`, and `sites-enabled/`.
+ The default test client is `localhost` with the shared secret `testing123`. Change or remove it before any network use.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install freeradius freeradius-utils
```

2. **Check the configuration and exit:**
```bash
$ sudo freeradius -C
```
+ A valid config exits with code 0.

3. **Run the server in debug mode in the foreground:**
```bash
$ sudo freeradius -X
```
+ Debug mode prints each request, the matched policy, and the reply. Stop it with `Ctrl+C`.

4. **Run the server as a service:**
```bash
$ sudo systemctl enable --now freeradius
$ sudo systemctl status freeradius
```

5. **Test a local user with `radtest`:**
```bash
$ radtest testuser testpass 127.0.0.1 0 testing123
```
+ The arguments are: user, password, server, NAS port number, and shared secret.
+ `Access-Accept` means the password is correct. `Access-Reject` means it is wrong. No reply means the server is down or the secret does not match.

6. **Use a different EAP method with `radtest`:**
```bash
$ radtest -t mschap testuser testpass 127.0.0.1 0 testing123
$ radtest -t pap testuser testpass 127.0.0.1 0 testing123
```
+ `-t` accepts `pap`, `chap`, `mschap`, or `eap-md5`.

7. **Send a custom packet with `radclient`:**
```bash
$ echo "User-Name=testuser,User-Password=testpass" | radclient -x 127.0.0.1:1812 auth testing123
```
+ `-x` prints the debug details. Commands are `auth`, `acct`, `status`, `coa`, `disconnect`, and `auto`.

8. **Watch RADIUS traffic on the network with `radsniff`:**
```bash
$ sudo radsniff -i eth0 -s testing123
```
+ `-s` is the shared secret that decrypts the request and reply attributes.

9. **Add a test user:**
```bash
$ sudo tee -a /etc/freeradius/3.0/users <<'EOF'
testuser Cleartext-Password := "testpass"
    Reply-Message := "Hello, %{User-Name}"
EOF
```
+ Then restart or reload the server and run `radtest` again.

10. **Add a client (access point or switch) in `clients.conf`:**
```text
client lab-ap {
    ipaddr = 192.168.1.20
    secret = change-this-secret
    shortname = lab-ap
}
```
+ The client IP address must match the source IP of the access point.

11. **Show the help of the tools:**
```bash
$ freeradius -h
$ radtest -h
$ radclient -h
$ radsniff -h
```

## Options

+ `freeradius -C` — check the configuration and exit.
+ `freeradius -X` — full debug in the foreground.
+ `freeradius -f` — run in the foreground without debug.
+ `freeradius -d <dir>` — use a different config directory. The default is `/etc/freeradius/3.0`.
+ `freeradius -l <file>` — write the log to this file.
+ `radtest -t <pap|chap|mschap|eap-md5>` — set the authentication method.
+ `radtest -x` — print debug output.
+ `radclient -x` — print debug details.
+ `radsniff -i <iface>` — capture on this interface.
+ `radcrypt --md5 <password>` — make an MD5 password hash for a test user entry.

## Notes

+ Kali: `sudo apt install freeradius freeradius-utils`. Arch: install the `freeradius` package.
+ Change the default `testing123` secret in `clients.conf`, or bind the server to `127.0.0.1` only.
+ The default config has a self-signed certificate in `/etc/freeradius/3.0/certs/`. Clients that check the server certificate reject this certificate unless they trust the CA. This is a useful test: it shows which clients pin or validate the CA.
+ Use `radtest` with `-x` or the server with `-X` when a client fails. Most failures come from a wrong shared secret, a missing client entry, or a TLS certificate mismatch.
+ For a WPA-Enterprise lab, pair the server with `hostapd` or with the AP in your lab. Set the AP to use this RADIUS server and the same shared secret.
+ Keep logs and test user passwords out of shared reports. The debug output includes credentials in clear text.
+ For credential capture testing on a rogue enterprise AP, use the patched server notes in `freeradius-wpe.md`.
