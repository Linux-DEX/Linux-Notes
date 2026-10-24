# Introduction

+ instaloader downloads Instagram content from the command line: profiles, posts, captions, stories, highlights, tagged posts and geotags
+ Saved as structured local files (image/video + JSON metadata + comments), which makes later OSINT analysis easy
+ Works anonymously for public profiles; logging in enables private follow feeds, stories and higher limits

# Commands

1. **Download a profile (posts + profile picture):**
```bash
$ instaloader someprofile
```
+ Creates a directory `someprofile/` with media and a `.json.xz` metadata file per post

2. **Profile picture only, no posts:**
```bash
$ instaloader --profile-only someprofile
```

3. **Include geotags and stories (requires login):**
```bash
$ instaloader --geotags --stories --login=youraccount someprofile
```

4. **Fast incremental update (only new posts):**
```bash
$ instaloader --fast-update --login=youraccount someprofile
```

5. **Download by hashtag or location:**
```bash
$ instaloader "#osint"
```

# Options

+ `--profile-only` — only the profile picture, no posts
+ `--geotags` — download and embed geotag metadata
+ `--stories` / `--highlights` — fetch stories and story highlights (login required)
+ `--login=<user>` — Instagram session for private/extra content
+ `--fast-update` — stop at first already-downloaded post
+ `--count=<n>` — limit number of posts fetched

# Notes

+ Kali: `apt install instaloader` (or `pip install instaloader`)
+ Arch: `pip install instaloader` or `yay -S python-instaloader`
+ Instagram aggressively rate-limits anonymous pulls — a login session and patience between profiles helps
+ Per-post JSON files contain captions, locations, likes: grep them for contacts, e-mails or bio links
+ Respect Instagram's terms; only collect your own accounts or content you are authorized to research
