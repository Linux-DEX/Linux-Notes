# tracepath

`tracepath` prints each hop to a host. It does not need root. It ships with `iputils`.

```bash
$ tracepath example.com
$ tracepath -n example.com
```

`-n` skips DNS lookups and prints addresses only. Rising latency or stars on one hop points at that hop or the link past it.

`traceroute` is the older command and often needs root or capabilities. Continuous ping-plus-traceroute lives in `security/network/mtr.md`.
