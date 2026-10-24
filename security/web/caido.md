# Introduction

+ Caido is a modern, Rust-based web security testing toolkit — a lighter alternative to Burp Suite.
+ It offers the same core workflow: intercepting proxy, request history, replay of individual requests, and automated workflows.
+ Uses HTTPQL, a query language to filter requests fast (e.g. `body:@/password/i`).
+ Ships as a browser-driven GUI plus a standalone `caido-cli` for local project management.

# Commands

1. **Launch the Caido GUI:**
```bash
$ caido
```
+ On first run it opens a local web interface (default at `http://localhost:8080`); follow the wizard to create/open a project.

2. **Download and install the CLI (Linux):**
```bash
$ mkdir ~/.caido-cli && cd ~/.caido-cli && (curl -sSf https://caido.cdn.dnscrypt.io/caido-cli/v0/download -o caido && chmod +x caido)
```

3. **Run the interactive CLI (REPL):**
```bash
$ caido-cli
```
+ Then use commands like `projects list`, `projects start <id>` inside the REPL.

4. **Serve an automation capture (headless project run):**
```bash
$ caido-cli --token <API_TOKEN> --project-id <UUID> --listen-port 8081
```

5. **Use HTTPQL in the GUI search bar** to filter history, e.g.:
```bash
$ # HTTPQL examples typed in the search box
```
+ `host:eq(example.com)` — only that host; `body:@/password/i` — body contains "password" (case-insensitive); `resp.code:eq(500)` — error responses only.

## Options

+ `--token` — API token from the GUI settings, authenticates CLI to a running instance.
+ `--listen-port` — custom port for the proxy/listener.
+ Replay tab: resend, edit, and diff responses; Automate tab: replace Intruder-style with workflows/fuzzing.

## Notes

+ First run requires a free account created at caido.io for the GUI download; CLI binaries are provided per-OS.
+ Change the UI port and theme in **Settings -> Network**; import Burp export if migrating.
+ The CA certificate is under **Settings -> Proxy -> CA Certificate** — macOS/Linux plus browser install needed for HTTPS.
+ Kali: `apt install caido` (recent Kali repos carry it; otherwise download from caido.io).
+ Arch: `yay -S caido` (community/AUR build) and `yay -S caido-cli` for the CLI.
