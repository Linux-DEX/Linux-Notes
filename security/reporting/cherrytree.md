# Introduction
+ Cherrytree is a hierarchical note organizer — tree of nodes with rich text, syntax-highlighted code blocks, tables and images.
+ The go-to "pentest report scratchpad" on Kali: one tree per engagement, nodes per host, sub-nodes per finding.
+ Everything lives in a single .ctb/.ctd file, so a snippet of evidence or the whole engagement vault is one file to copy to your evidence folder.
+ Password protectable and exportable to PDF/HTML/plain text for dropping into a report skeleton.

# Commands
1. **Launch the app (it's a GUI, that's basically it):**
```bash
$ cherrytree
```
+ Opens the last-used document automatically.

2. **Open a specific engagement notes file directly:**
```bash
$ cherrytree ~/engagements/acme/acme-notes.ctd
```

3. **Open a fresh empty notes file (same pattern as opening any .ctd):**
```bash
$ cherrytree new-notes.ctd
```
+ Nonexistent files are offered for creation on exit — or File → New inside the GUI.

4. **CLI export a tree to HTML for pasting into a report (unattended):**
```bash
$ cherrytree --export-to-html acme-notes.ctd
```
+ Headless-friendly when you automate report fragments.

5. **Inspect lock/unlock flags useful for storing encrypted docs:**
```bash
$ cherrytree --password-protection-enable 2>/dev/null
```
+ When the doc is password-protected, opening in CLI prompts for it.

## Options / Features
+ Ctrl+N / Ctrl+L — new node / find in notes; the tree's speed keys matter.
+ Node properties: set each node to text/code/HTML/markdown/RST, with its own highlight language.
+ Links per node: link to another node, file, or webpage for chain-of-evidence mapping.

## Notes
+ Install on Kali: `apt install cherrytree`.
+ Arch: `pacman -S cherrytree`.
+ Workflow tip: pre-seed an 'engagement template' .ctb with standard sections (scope, findings, evidence, post-mortem) and clone it per job.
+ Snippet nodes make great automated log capture: clip-paste terminal output into code nodes with highlighting for report narration.
+ Compared with Dradis/Faraday (see their notes), it's a local single-file format — fine solo, but no collaboration; export for the team.
