# Introduction
+ kali-tweaks is Kali's official configuration helper GUI — a few-click fixer for the messy parts of a Kali install.
+ Sections cover **Repositories** (choose kali-rolling vs last-snapshot vs experimental, add bleeding-edge sources), **VM/VNC tweaks**, **Shell & terminal**, **Desktop look**, and **USB** tools enable.
+ The killer feature is one-click flat change sets: turning on the kali-experimental repo, bolting on zsh, optimizing the image for VMware/VirtualBox, with sane defaults instead of manual file editing.
+ Ships only in Kali — it's distro-specific plumbing, not a general auditor; short and practical tool.

# Commands
1. **Launch the GUI (start here):**
```bash
$ sudo kali-tweaks
```
+ Categories appear as tabs: Networking, Services, Customization, Virtualization, Hardening... (the exact set varies by release).

2. **Do the classic "fix my repos" tour:** Repositories tab → **Enable kali-rolling** + optionally *kali-experimental* / bleeding-edge sources.
```bash
$ grep -E "kali-" /etc/apt/sources.list
```
+ Verify the resulting sources.list after you hit Apply; bad repo files are the #1 Kali apt breakage.

3. **VM friendly settings (Virtualization tab):** turn off screen-locking, disable automatic updates on snapshots, install virtualization guest agents.
```bash
$ apt list --installed | grep -E "open-vm-tools|virtualbox-guest"
```
+ Confirm the guest integrations actually landed after Apply.

4. **Switch shell behavior (Shell & Terminal tab):** toggle zsh prompt/vim-mode or enable fish-like complements cleanly.
```bash
$ echo $SHELL
```

5. **Re-check what tweaks actually changed (audit your own tweaks):**
```bash
$ dpkg -l | grep kali-tweaks
$ git -C /etc/... log --oneline 2>/dev/null || grep -h "changed" ~/.config/kali-tweaks.log 2>/dev/null
```
+ There's no built-in history view — know what you changed to be able to roll back.

## Options
+ GUI-only tool; no CLI switches beyond `kali-tweaks` (it maps onto system changes in /etc, not its own config schema).
+ Sections commonly seen: **Repositories**, **Services** (enable/disable services like Apache/SSH), **Display manager**, **Sudo & Printing**, **Virtualization**.
+ Some sections need `sudo`; the GUI prompts — running as your normal user then escalating is the intended path.

## Notes
+ Install on Kali: part of the base image — `apt install kali-tweaks` if you run a minimal/headless variant.
+ Arch: not available, and never will be distro-agnostic — it's purely a Kali tool.
+ Rollback rule: it edits /etc/apt/sources.list and service enablement directly; journal each tab before Apply if you're image-baking.
+ It only configures Kali *defaults* — it doesn't scan, attack, or audit anything; for that see security/auditing notes (lynis, etc.).
+ After repo changes always do `apt update` and check for errors before installing anything — broken experimental sources will wedge apt.
