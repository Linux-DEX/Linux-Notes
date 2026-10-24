# Introduction
+ mitmproxy is an interactive HTTP(S) man-in-the-middle proxy suite for inspecting, modifying, and replaying web traffic.
+ Three front-ends ship with it: `mitmproxy` (terminal UI), `mitmweb` (browser GUI), and `mitmdump` (scriptable CLI).
+ Designed for debugging, pentesting, and API analysis of anything that speaks HTTP/2, HTTP/1, or WebSocket.
+ Works with browsers, phones, desktop apps — anything you can point at an HTTP proxy.

# Commands
1. **Start the interactive terminal proxy on the default port 8080:**
```bash
$ mitmproxy
```

2. **Start the browser-based GUI instead (opens at http://127.0.0.1:8081):**
```bash
$ mitmweb
```

3. **Point a browser (e.g. Firefox) at the proxy:**
```bash
$ firefox --proxy-server http://127.0.0.1:8080
```

4. **Install mitmproxy's CA certificate — browse to** http://mitm.it **while proxied and trust it per the OS instructions:**
```bash
# On macOS: add mitmproxy-ca-cert.pem to the System keychain and trust it
# On Linux: copy to /usr/local/share/ca-certificates/ first
$ sudo update-ca-certificates
```

5. **Script the proxy — run a Python handler on every flow:**
```bash
$ mitmdump -s script.py
```
+ script.py defines hooks like `def request(flow)` or `def response(flow)` to rewrite traffic.
+ Example: `flow.response.status_code = 404` inside `response(flow)` fakes every status.

6. **Save all traffic to a file, then replay it back against a server:**
```bash
$ mitmdump -w flows.mitm
$ mitmdump -r flows.mitm --set server_replay_files=flows.mitm
```

## Options
+ `-p PORT` — listen on a custom port instead of 8080.
+ `--set block_global=false` — allow clients other than localhost; add `--ignore-hosts '^(?!.*example\.com)'` to skip hosts.
+ `-s script.py` / `-w FILE` / `-r FILE` — load a script / write flows / read flows back in.
+ `--mode transparent` — use as a transparent (non-proxy-aware) gateway.

## Notes
+ `mitmproxy` is TUI: arrow keys pick a flow, `ENTER` opens it, `e` edits, `r` replays, `q` quits.
+ Without the CA cert installed, HTTPS clients will show certificate warnings; that is expected.
+ Homebrew also installs it: `brew install mitmproxy` (macOS/Linux) or `pip install mitmproxy`.
+ On Kali: `apt install mitmproxy`; on Arch: `pacman -S mitmproxy` or from AUR `yay -S mitmproxy`.
+ Docs live at https://docs.mitmproxy.org — read them for the full Python scripting API.
