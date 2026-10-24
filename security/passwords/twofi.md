# Introduction
+ TWOFI (Twitter Words Of Interest) builds a wordlist from a Twitter user's recent tweets.
+ It harvests words and phrases from timelines to build candidate passwords for targeted attacks.
+ Feeds nicely into john/hashcat for OSINT-driven dictionary attacks.

# Commands
1. **Collect words from a target's timeline:**
```bash
$ twofi -u target > words.txt
```
+ `-u` takes a comma-separated list of usernames whose timelines to harvest.

2. **Merge words from several accounts:**
```bash
$ twofi -u user1,user2,user3 > combined.txt
```

3. **Set a minimum word length:**
```bash
$ twofi -u target --count --min 5 > filtered.txt
```
+ `--count` shows how often each word occurred; `--min` filters by length.

4. **Save results with prompt-style debug output for review:**
```bash
$ twofi -u target -o twofi-out.txt
```

## Notes
+ On Kali: `apt install twofi` (Kali repo; tool may require an active Twitter/X API setup today).
+ On Arch: `yay -S twofi` (install via AUR).
+ Twitter changed its API rules over the years - the tool may need a paid/keyed account.
+ Combine the words with mutations via rsmangler or bopscrk for stronger candidates.
+ Filter out stop words manually to keep the wordlist small.
