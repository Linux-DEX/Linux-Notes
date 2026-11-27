# wget

`wget` downloads a URL straight to a file on disk. Prefer it when you want resume and recursive fetch. For one-off HTTP inspection, use `linux/curl.md` or `linux/httpie.md`.

```bash
$ sudo pacman -S wget
$ wget https://example.com/file.tar.gz
$ wget -O out.tar.gz https://example.com/file.tar.gz
$ wget -c https://example.com/file.tar.gz
```

With no `-O`, wget names the file from the URL. `-O` sets the local name. `-c` continues a partial download.

Save into a directory:

```bash
$ wget -P ~/Downloads https://example.com/file.tar.gz
```
