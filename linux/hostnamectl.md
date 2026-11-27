# hostnamectl

`hostnamectl` shows and sets the system hostname. It ships with systemd.

```bash
$ hostnamectl
$ hostnamectl hostname
```

The first command prints hostname, chassis, OS, and kernel. The second prints only the hostname.

Set a new static hostname (needs root):

```bash
$ sudo hostnamectl set-hostname <name>
```

The change writes `/etc/hostname` and updates the kernel hostname. Open a new shell or re-login to see it in the prompt. `hostname` and `hostname -I` still work; `-I` prints addresses, not the name.
