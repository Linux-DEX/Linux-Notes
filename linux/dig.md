# dig

`dig` queries DNS and prints the answer section. Install `bind` for the tools package on Arch (`dig` and `host` both come from it).

```bash
$ sudo pacman -S bind
$ dig example.com
$ dig +short example.com
$ dig +short MX example.com
$ dig @1.1.1.1 example.com
```

`+short` prints only the answer. `MX` is mail exchangers. `@1.1.1.1` asks that resolver instead of the system default.

`host` is a shorter form of the same query:

```bash
$ host example.com
```

When `systemd-resolved` manages DNS on this machine, `linux/resolvectl.md` shows what resolver the system actually uses.
