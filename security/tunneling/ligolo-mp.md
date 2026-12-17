# Introduction

+ Ligolo-MP is a multiplayer version of `ligolo-ng`. It makes a tunnel with a TUN interface, not a SOCKS proxy.
+ The main binary `ligolo-mp` starts the server, the terminal dashboard, and (in single-player mode) the local client.
+ The server creates agent binaries for Linux, FreeBSD, macOS, and Windows 7+. An agent runs on the target host and connects out to the server.
+ Multiple operators can share the server and use tunnels at the same time.
+ Ligolo-MP manages the TUN interfaces and routes for you. You add routes in the dashboard.
+ The tunnel gives your host a real network interface. Tools such as `nmap`, `curl`, and a browser use the internal addresses directly.
+ For the simpler single-user tool, see `ligolo-ng.md` in this folder. Use Ligolo-MP only on systems that you are authorized to test.

# How it works

```
 Operator host                         Ligolo-MP server                 Target (agent)         Internal network
 +-----------------+   client link   +----------------------+  mTLS    +--------------+      +------------------+
 | ligolo-mp-client|===============> | ligolo-mp server     |<========>| agent         |----->| 10.10.10.5:445   |
 | (multiplayer)   |  :58008         | dashboard + TUNs     |  :11601  | (no root)     |      | 10.10.10.0/24    |
 +-----------------+                 +----------------------+          +--------------+      +------------------+
 | single-player: the same host runs the client and the server.                                    |
 +-------------------------------------------------------------------------------------------------+
```

+ You start the server. Use the dashboard to create an agent. Run the agent on the target. The agent connects to the server on port 11601.
+ The dashboard shows the session, the interfaces of the agent, the routes, and the redirectors.
+ Add a route for the internal network. Start a relay. The server sends the route traffic through the agent.
+ The server does not make a VPN between the operators and itself. In multiplayer mode, the client reaches the server over your own network or VPN (for example WireGuard).

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install ligolo-mp
```
+ The package provides `ligolo-mp` (server and single-player client) and `ligolo-mp-client` (multiplayer operator client).

2. **Show the help:**
```bash
$ ligolo-mp -h
$ ligolo-mp-client -h
```

3. **Start the server in single-player mode:**
```bash
$ sudo ligolo-mp
```
+ Single-player mode needs root for the TUN interface and the routes. The dashboard opens in the terminal.
+ Start the server in the background with daemon mode:
```bash
$ sudo ligolo-mp -daemon
```

4. **Start the server with a custom agent port:**
```bash
$ sudo ligolo-mp -agent-addr 0.0.0.0:443
```
+ The agent connections use port 11601 by default. Pick a port that the target can reach out to.

5. **Connect a multiplayer operator client:**
```bash
$ ligolo-mp-client
```
+ The client connects to the server with your operator certificate. Ask the server administrator for the operator file. Use a VPN between the client host and the server first.
+ The server listens for operators on port 58008 by default (`-operator-addr`).

6. **Use the dashboard:**
+ Use `Tab` to move between the panes: sessions, agent interfaces, routes, redirectors, and logs.
+ Create an agent binary from the dashboard, copy it to the target, and run it. The agent connects to the server on port 11601.
+ Add a route for the internal network, for example `10.10.10.0/24`, and start the relay.

7. **Test the route from the operator host:**
```bash
$ nmap -sT -p 445,3389 10.10.10.5
```
+ Use TCP connect scans (`-sT`) through a TUN tunnel.

8. **Open the admin menu:**
+ Press `Ctrl+A` in the dashboard. The admin menu creates users, operator files, and certificates.

## Options

+ `-agent-addr <addr:port>` — listen address for agents. The default is `0.0.0.0:11601`.
+ `-operator-addr <addr:port>` — listen address for multiplayer operator clients. The default is `0.0.0.0:58008`.
+ `-daemon` — run the server as a daemon.
+ `-insecure-agents` — turn off certificate checks for agents. Do not use it on an untrusted network.
+ `-max-connection <n>` — connection pool size for each tunnel. The default is 1024.
+ `-max-inflight <n>` — maximum number of in-flight TCP connections. The default is 4096.
+ `-v` — verbose mode.
+ `ligolo-mp-client -v` — verbose mode for the operator client.

## Notes

+ Kali: `sudo apt install ligolo-mp`.
+ Arch: use the release binary from `github.com/ttpreport/ligolo-mp/releases`, or check the AUR.
+ Single-player mode is the easy start. Multiplayer mode needs separate infrastructure: a server that operators can reach, plus a VPN or tunnel for operator traffic.
+ The agent needs no root. The server needs root for TUN interfaces and routes.
+ Use one agent for each pivot. Two agents on the same host can make the session unstable.
+ A route for a network that overlaps your local network can break your own connection. Check your local routes first.
+ `-insecure-agents` permits a man-in-the-middle attack. Use the default certificate checks.
+ Stop the relays and routes when the test ends. Remove the agents from the targets.
+ For the full procedure, see the upstream wiki: `github.com/ttpreport/ligolo-mp/wiki`.
