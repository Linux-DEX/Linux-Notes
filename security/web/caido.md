# Introduction

+ Caido is a web security testing proxy. It is written in Rust. It is a lighter alternative to Burp Suite.
+ Caido sits between the browser and the target. It records each request and each response in the project history.
+ The main tools are Intercept, HTTP History, Replay, Automate (fuzzing), and Workflows (automation).
+ You filter the traffic with HTTPQL. HTTPQL is a query language with a syntax that is near to SQL.
+ Caido runs as a desktop application or as a headless CLI (`caido-cli`) on a server.

# How it works

```
 Browser                 Caido                     Target
+---------+   HTTP(S)   +-------------------+     +---------+
| client  |<----------->| proxy  :8080      |<--->| server  |
+---------+             | history + HTTPQL  |     +---------+
                        | Replay / Automate |
                        +-------------------+
                                  |
                                  v
                          project database
```

+ The browser sends each request to the Caido proxy. Caido sends the request to the target and returns the response. Caido stores both in the project.
+ For HTTPS, the browser must trust the Caido CA certificate. Without the certificate, the browser shows a TLS error.
+ A request is in scope when the host matches the scope rules. Set the scope first, or the history fills with noise.

# Commands

1. **Start the desktop application:**
```bash
$ caido
```
+ The UI opens at `http://127.0.0.1:8080` by default. The first start asks you to log in and to create a project.

2. **Start the headless CLI on a server:**
```bash
$ caido-cli -l 127.0.0.1:8080 --no-open
```
+ `--no-open` stops the automatic browser start. Use `--data-path /srv/caido` to keep the project data on a persistent disk.

3. **Change the proxy and the UI port:**
```bash
$ caido --proxy-listen 127.0.0.1:9090 --ui-listen 127.0.0.1:8000
```

4. **Get the CA certificate:**
+ Open **Settings -> Network -> CA Certificate -> Download**. Install the certificate in the browser trust store, or use a separate browser profile for testing.

5. **Set the scope:**
+ Open **Settings -> Scope**. Add the target host and the related domains.

6. **Filter the history with HTTPQL:**
```text
req.host.eq:"example.com"
req.method.eq:"POST" AND resp.code.eq:200
resp.code.gte:400 AND resp.code.lt:500
req.path.regex:"/(login|auth|signin)/"
req.host.cont:"api" OR req.path.cont:"/api/"
req.path.ncont:"/static"
```

7. **Send a request to Replay:**
+ Right-click the request, then select **Send to Replay**. Change the request and click **Send**. Use **Diff** to compare two responses.

8. **Fuzz a parameter in Automate:**
+ Right-click the request, then select **Send to Automate**. Add a payload position, select a wordlist, and start the run.
+ Use **Match & Replace** to add a header or a cookie to each request in a session.

## HTTPQL

```
req . host . eq : "example.com"
 |      |     |        |
 |      |     |        +- value (quote a string, do not quote a number)
 |      |     +---------- operator
 |      +---------------- field
 +----------------------- namespace: req, resp, row, preset, source
```

+ The namespaces are `req` (requests), `resp` (responses), `row` (the table row number), `preset` (a saved filter), and `source` (the Caido feature).
+ Operators for strings: `eq`, `ne`, `cont`, `ncont`, `like`, `nlike`, `regex`, `nregex`.
+ Operators for numbers and dates: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`.
+ There is no `NOT` keyword. Use the negative operator, for example `req.path.ncont:"/static"`.
+ Combine clauses with `AND`, `OR`, and parentheses. A quoted string alone searches the raw request and response: `"password"`.
+ More examples:
  - `req.host.eq:"example.com" AND req.path.cont:"/admin"`
  - `resp.code.eq:200 AND resp.len.gt:100000`
  - `req.created_at.gt:"2026-01-01T00:00:00Z"`
  - `preset:"My filter"`

## Options

+ `-l, --listen <addr:port>` — the UI and proxy address.
+ `--proxy-listen` / `--ui-listen` — separate addresses for the proxy and the UI.
+ `--no-open` — do not open a browser tab.
+ `--data-path` — the directory for the projects.
+ `--allow-guests` — permit a login without an account (team use only).
+ `--invisible` — the proxy does not change the traffic headers.
+ `--debug` — write debug logs.

## Notes

+ Get the archive from `caido.io/download`. A free account is necessary for the desktop build.
+ Kali: `apt install caido` if your image includes the package; otherwise use the archive. Arch: `yay -S caido`.
+ The proxy sees plaintext only when the client trusts the CA certificate. An application with certificate pinning ignores the proxy.
+ Do not put the proxy on `0.0.0.0` on an untrusted network. Other hosts can then use your session.
+ A large project makes the UI slow. Use one project for each engagement.
+ HTTPQL syntax changed between versions. The old form `host:eq(example.com)` is not valid in current versions. Use `req.host.eq:"example.com"`.
+ Use the **Developer** page to make a personal access token for headless scripts. Keep the token in an environment variable (`CAIDO_PAT`), not in a file.
