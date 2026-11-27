# curl

`curl` fetches a URL and writes the body to stdout. Arch usually ships it. For a colour HTTP client with simpler JSON POSTs, use `linux/httpie.md`.

```bash
$ curl https://example.com
$ curl -I https://example.com
$ curl -o file.html https://example.com
$ curl -L https://example.com
```

`-I` prints response headers only (HEAD). `-o` saves the body to a file. `-L` follows redirects.

Send a header or a POST body:

```bash
$ curl -H "Authorization: Bearer <token>" https://example.com/api
$ curl -X POST -d 'name=ada' https://example.com/api
```

`-f` fails on HTTP error status. `-s` hides the progress meter. Combine them as `-fsSL` for scripts that download and must stop on failure.
