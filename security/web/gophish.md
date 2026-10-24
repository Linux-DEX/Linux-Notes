# Introduction

+ Gophish is an open-source phishing framework for running simulated phishing campaigns (security awareness training, red-team email ops).
+ Web UI covers the whole workflow: landing pages, email templates, sending profiles, user groups, and campaign scheduling with per-recipient tracking.
+ Tracks opens (tracking pixel), clicks, and submitted data, then shows campaign results in one dashboard.
+ Written in Go — single binary, no external database needed.

# Commands

1. **Start Gophish (default admin login locally):**
```bash
$ gophish
```
+ On first run it prints the generated admin password in the console log.

2. **Kali wrapper for the same service:**
```bash
$ gophish-start
```
+ Launches the binary and logs the URL and admin password.

3. **Open the admin UI:**
```bash
$ https://localhost:3333
```
+ Default login `admin:<printed-password>` — change it right away in the *Settings* tab.

4. **Edit listening addresses / TLS config:**
```bash
$ sudo nano /etc/gophish/config.json
```
+ Change `admin_url`, `phish_url`, and HTTPS cert paths before an engagement.

5. **Typical workflow in the GUI:**
+ *Sending Profiles* (SMTP creds) → *Landing Pages* (with "capture credentials" checkbox) → *Email Templates* → *Users & Groups* → *Campaigns* → launch, then watch the *Results* page.

6. **Send a test campaign email quickly from CLI (SMTP check):**
```bash
$ swaks --to test@example.com --from test@yourdomain.com --server mail.yourdomain.com:587 --au user --ap pass
```
+ Handy to verify sending-profile credentials outside the UI.

## Options

+ `config.json` keys: `admin_server`, `phish_server`, `api_key`, `contact_address`, `smtp` TLS details.
+ REST API: every object is also exposed at `/api/campaigns/`, `/api/templates/` — automation via `curl` with the `Authorization: <API key>` header.
+ Landing page option **Capture Submitted Passwords** — stores plaintext creds (useful for reporting, but handle carefully).

## Notes

+ Use only for authorized internal training or red-team work — real phishing outside your engagement is illegal.
+ Reduce spam-folder misses by setting SPF/DKIM/DMARC correctly for the sending domain before the campaign.
+ Campaign results show a timeline per recipient: opened, clicked, submitted — export CSV per campaign.
+ Kali: `apt install gophish`.
+ Arch: `yay -S gophish` (AUR) or download the Linux binary from github.com/gophish/gophish/releases.
