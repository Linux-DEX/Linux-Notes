# Introduction

+ `code-oss` is the open-source build of Visual Studio Code for Kali Linux.
+ It is a code editor for the edit, build, and debug cycle. It supports syntax highlighting, navigation, debugging, and extensions.
+ It is not a security tool. It is useful for editing scripts, payload source, reports, and configuration files.
+ Microsoft builds the closed-source Visual Studio Code from the open-source `code-oss` code. The two builds are not the same product.
+ The Kali package gives the `code-oss` command. The `code` and `vscode` commands print a short note and then start `code-oss`.

# How it works

```
 code / vscode (Kali wrapper)  --->  code-oss  --->  editor window + extensions
```

+ The editor reads files from your disk. Extensions run with your user rights.
+ A workspace is one folder (or several folders) that you open in the editor. Settings per workspace live in `.vscode/`.
+ Kali ships the package with Node.js as a dependency. The installed size is large (about 2.4 GB).

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install code-oss
```

2. **Open the editor:**
```bash
$ code-oss
```

3. **Open a file or a folder:**
```bash
$ code-oss notes.md
$ code-oss .
```

4. **Use the Kali wrappers:**
```bash
$ code notes.md
$ vscode .
```
+ The wrappers print a message: `code is not the binary you may be expecting ... Starting code-oss for you...`
+ Then they start the `code-oss` binary.

5. **Check the installed version:**
```bash
$ code-oss --version
```

6. **Open the command palette inside the editor:**
```text
Ctrl+Shift+P
```
+ Select `Preferences: Open Settings (JSON)` to edit the user settings.
+ Select `Preferences: Open User Snippets` to add reusable text snippets.

7. **Open the integrated terminal:**
```text
Ctrl+`
```
+ The terminal starts in the workspace folder.

8. **Open a file at a line and column:**
```bash
$ code-oss --goto src/app.py:42:5
```

## Options

+ `code-oss [path]` — open a file or a folder.
+ `code-oss -` — read file content from standard input and open it in a new file.
+ `--goto <file>:<line>:<column>` — open a file at a position.
+ `--version` — print the version.
+ `--help` — print the command-line help.
+ Inside the editor: `F1` or `Ctrl+Shift+P` opens the command palette. `Ctrl+P` finds a file by name. `Ctrl+Shift+F` finds text in the workspace.

## Notes

+ Kali: `sudo apt install code-oss`. The package is big, so check free disk space first.
+ Arch: install `code-oss` from the official repositories, or use VSCodium.
+ Other systems: use VSCodium (a telemetry-free build) or the upstream VS Code from Microsoft.
+ Extensions and workspaces are two common ways to lose data:
  - Extensions run code with your user rights. Install extensions only from a source that you trust. Check the publisher.
  - A workspace can contain settings and tasks (`.vscode/tasks.json`, `.vscode/launch.json`). Do not accept a workspace task from an untrusted repository without reading it first.
+ For note-taking tools, see `obsidian.md`. For a terminal editor, see `linux/vim.md`.
