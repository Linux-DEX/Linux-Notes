# speedtest

`speedtest` measures download and upload throughput against Ookla's servers. The Arch package name is `speedtest-cli` for the Python client, or `ookla-speedtest-bin` from the AUR for the official binary. The command below uses the repo package.

```bash
$ sudo pacman -S speedtest-cli
$ speedtest-cli
$ speedtest-cli --simple
```

`--simple` prints ping, download, and upload only. The full run prints server choice and more detail. This tests the path from this machine to the chosen server, not the ISP's advertised line rate alone.
