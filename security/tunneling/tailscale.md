# Introduction

+ Tailscale builds a private network (a tailnet) between machines. It uses WireGuard for the encrypted data path.
+ The package has two parts: `tailscaled` (the daemon) and `tailscale` (the command line tool).
+ Each machine gets a stable 100.x.y.z address and a DNS name in the tailnet.
+ Login uses an identity provider (Google, Microsoft, GitHub, or another SSO provider). There are no per-device firewall rules and no port forwarding to open.
+ Tailscale can also share a subnet route, offer an exit node, serve a local web page, and run SSH.
+ For a security test, Tailscale gives your team a simple way to reach a lab or a pivot host without a public port.
+ Tailscale is a commercial service with an open-source client. Check your engagement rules before you send client traffic through a third-party control plane.

# How it works

```
 Machine A (100.64.1.10)            Coordination server              Machine B (100.64.2.20)
 +---------------------+            (login, ACL, keys)             +---------------------+
 | tailscaled daemon   |<========= control channel (HTTPS) ========>| tailscaled daemon   |
 | tailscale CLI       |                                           | tailscale CLI       |
 +----------+----------+                                           +----------+----------+
            |                                                                 |
            +================ WireGuard encrypted data path ==================+
                              (direct, or through a relay)
```

+ `tailscale up` registers the machine and opens a browser (or prints a URL) to log in.
+ Tailscale exchanges public keys through the coordination server. Data goes between the two machines directly when it can. When NAT or a firewall blocks a direct path, Tailscale uses a relay (DERP).
+ The admin console controls the ACLs (which machine can reach which port) and approves subnet routes and exit nodes.
+ The daemon creates a TUN interface named `tailscale0` by default. It needs root.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install tailscale
```

2. **Install on Linux with the upstream script:**
```bash
$ curl -fsSL https://tailscale.com/install.sh | sh
```
+ Read the script before you run it.

3. **Start the daemon:**
```bash
$ sudo systemctl enable --now tailscaled
```

4. **Connect the machine to your tailnet:**
```bash
$ sudo tailscale up
```
+ Follow the printed login URL in a browser. With a headless server, copy the URL to a browser on your own machine.

5. **Connect with Tailscale SSH enabled:**
```bash
$ sudo tailscale up --ssh
```

6. **Show the status and the peer list:**
```bash
$ tailscale status
```
+ A direct connection shows a `direct` path. A `relay` path goes through DERP.

7. **Show the Tailscale IP addresses:**
```bash
$ tailscale ip
$ tailscale ip -4
$ tailscale ip -6
```

8. **Test the path and the reachability to a peer:**
```bash
$ tailscale ping host
$ tailscale netcheck
```

9. **SSH to another machine in the tailnet:**
```bash
$ tailscale ssh user@host
```
+ This works only when the target has `--ssh` enabled and the ACL permits it.

10. **Share a local directory or send a file:**
```bash
$ tailscale file cp ./notes.txt host:
$ tailscale file get ./inbox
```

11. **Serve a local web page to the tailnet only:**
```bash
$ sudo tailscale serve 8080
$ tailscale serve status
```
+ The page is at `https://<machine>.<tailnet>.ts.net/`. Only machines in the tailnet can reach it.

12. **Publish a local web page to the public internet with Funnel:**
```bash
$ sudo tailscale funnel 8080
```
+ Funnel is off by default. You must enable it in the admin console. Only enable it for a page that is meant to be public.

13. **Use another machine as an exit node:**
```bash
$ sudo tailscale up --exit-node=100.64.1.50
$ tailscale exit-node list
```
+ The exit node itself must advertise the exit node option. Approve it in the admin console.

14. **Advertise a subnet route (for example a lab network):**
```bash
$ sudo tailscale up --advertise-routes=10.10.10.0/24
```
+ Then approve the route in the admin console. Other machines can use the route if the ACL allows it.

15. **Disconnect or log out:**
```bash
$ sudo tailscale down
$ tailscale logout
```

16. **Get a TLS certificate for a tailnet name:**
```bash
$ tailscale cert machine.tailnet.ts.net
```

## Options

+ `tailscale up` — connect the machine. Flags include `--ssh`, `--exit-node <ip>`, `--advertise-routes <cidr>`, and `--accept-routes`.
+ `tailscale down` — disconnect but keep the login.
+ `tailscale logout` — disconnect and expire the node key.
+ `tailscale status [--json]` — show the state of the daemon and the peers.
+ `tailscale ip [-4|-6]` — print the Tailscale addresses.
+ `tailscale ping <host>` — test the path at the Tailscale layer.
+ `tailscale netcheck` — test the local network conditions and NAT type.
+ `tailscale ssh <user@host>` — SSH over the tailnet.
+ `tailscale serve <port>` — serve a local port to the tailnet.
+ `tailscale funnel <port>` — serve a local port to the public internet.
+ `tailscale exit-node list` — list the available exit nodes.
+ `tailscaled -tun <name>` — set the TUN interface name. The default is `tailscale0`.
+ `tailscaled -socks5-server <addr:port>` — run a local SOCKS5 proxy through the node.
+ `tailscale --socket <path>` — use a different daemon socket. The default is `/var/run/tailscale/tailscaled.sock`.

## Notes

+ Kali: `sudo apt install tailscale`.
+ Arch: install `tailscale` from the official repositories, or use the upstream install script.
+ `tailscale up` needs root or the proper `sudo` rights for `tailscaled`. `tailscale status` and `tailscale ip` work as a normal user.
+ The default ACL in a new tailnet allows all machines to reach all ports of each other. Set ACLs before you add a shared or untrusted machine.
+ Funnel makes a local service public on the internet. Use it only for a service that is made for public access, and never for an admin panel.
+ An exit node sends all your internet traffic through that machine. Use only an exit node that you control.
+ Tailscale auth keys and the node state file (`/var/lib/tailscale/tailscaled.state`) are secrets. Protect them. A node key can join the machine to the tailnet.
+ For a client engagement, do not expose the client network through a third-party relay unless the client agrees. For a self-hosted alternative, see `wireguard.md` in the privacy folder.
