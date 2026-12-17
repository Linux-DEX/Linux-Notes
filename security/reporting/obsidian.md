# Introduction

+ Obsidian is a note-taking application. It stores each note as a Markdown file on your device.
+ A vault is a folder of Markdown files. You can open the same folder with any text editor.
+ Obsidian adds links between notes, a graph view, tags, a canvas, and plugins.
+ In security work, a vault is a good place for engagement notes, commands, findings, and report drafts.
+ The data stays local unless you add a sync service or a plugin that sends it out.
+ Obsidian is not a security scanner. It is a note and report-writing tool.

# How it works

```
 Vault folder (your disk)
   |-- note.md
   |-- findings/
   |     |-- finding-01.md
   |-- assets/
   |-- .obsidian/          (settings, plugins, themes)
   |
   +--> Obsidian app reads and writes these plain files.
```

+ A note is plain text with Markdown syntax. The `[[note name]]` form makes a link to another note.
+ Settings and community plugins live in the hidden `.obsidian/` folder inside the vault.
+ Community plugins run with the rights of your user. Install only plugins that you trust.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install obsidian
```

2. **Start Obsidian:**
```bash
$ obsidian
```
+ On first start, select **Create new vault** or **Open folder as vault**.

3. **Open an existing folder as a vault:**
+ Start Obsidian, then use **Open folder as vault**. Select the folder that holds your Markdown files.

4. **Make a vault from the terminal:**
```bash
$ mkdir -p ~/vaults/engagement
$ obsidian
```
+ Then open `~/vaults/engagement` as a vault.

5. **Write a note:**
+ Create a file with any text editor, for example:
```bash
$ cat > ~/vaults/engagement/scope.md <<'EOF'
# Scope

- Target: 10.10.10.0/24
- Window: 2026-01-10 09:00 to 18:00
- Contact: lab-owner@example.com
EOF
```
+ Obsidian shows the new file at once.

6. **Link notes:**
```text
[[scope]]  [[finding-01]]
```
+ Type `[[` while editing to search for a note by name.

7. **Open the command palette:**
```text
Ctrl+P
```
+ Use it to run commands such as **Toggle reading view** or **Open graph view**.

8. **Back up the vault:**
```bash
$ tar -czf vault-backup.tar.gz -C ~/vaults engagement
```
+ The archive holds the notes and the `.obsidian` settings.

## Notes

+ Kali: `sudo apt install obsidian`. The package is large because it includes the Electron app.
+ Arch: use the AUR package, or the AppImage or Flatpak from the upstream site.
+ A vault is an ordinary folder. You can edit it with `vim`, `git`, or a script. This makes it easy to diff and back up.
+ Keep client data out of cloud-synced vaults unless your contract allows it. Use a local folder or an approved sync tool. For file sync between your own machines, see `syncthing.md` and `rclone.md`.
+ Community plugins can read all files in the vault and can use the network. Before you install a plugin, check the author and the permissions.
+ Turn off automatic updates if you work offline. Install updates only after you check them.
+ For report collaboration tools, see `cherrytree.md`, `dradis.md`, and `faraday.md` in this folder.
