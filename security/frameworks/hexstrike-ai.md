# Introduction

+ HexStrike AI is an AI-powered automation platform for security testing. It uses MCP (Model Context Protocol).
+ It has two parts:
  - `hexstrike_server` — the local API server. It runs the tools, the agents, and the analysis logic on port 8888.
  - `hexstrike_mcp` — the MCP client. An AI client (Claude Desktop, Cursor, VS Code Copilot, and others) starts it, and it calls the server.
+ The platform has more than 150 integrated modules and security tools. It maps the tool results to the API, so an AI agent can call `nmap`, `ffuf`, `sqlmap`, and other tools through MCP.
+ HexStrike AI does not include a model. You connect your own AI client and model.
+ Use it only on systems that you own, or that you have written permission to test.

# How it works

```
 AI client (Claude / Cursor / VS Code)        MCP client                  API server                    tools
 +------------------+   tool call   +------------------+   HTTP    +------------------+   exec   +--------+
 |  LLM assistant   |<=============>|  hexstrike_mcp   |<=========>| hexstrike_server |--------->| nmap   |
 +------------------+               +------------------+  :8888    +------------------+          | ffuf   |
                                                                   | agents + API     |          | ...    |
                                                                   +------------------+          +--------+
```

+ The AI client starts `hexstrike_mcp` as a stdio MCP server. The MCP client sends tool requests to `hexstrike_server` over local HTTP.
+ The server starts the local tool with the arguments that the API call gives. It returns the output to the AI client.
+ The default server address is `http://127.0.0.1:8888`. Keep it on localhost unless you put an authenticated proxy in front.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install hexstrike-ai
```
+ The package installs the commands `hexstrike_server` and `hexstrike_mcp`.

2. **Start the API server:**
```bash
$ hexstrike_server
```
+ The default port is 8888. Use `--port` to change it, or `--debug` for debug logs:
```bash
$ hexstrike_server --debug --port 8888
```

3. **Check that the server is up:**
```bash
$ curl http://127.0.0.1:8888/health
```

4. **Start the MCP client by hand (for a test):**
```bash
$ hexstrike_mcp --server http://127.0.0.1:8888
```
+ For normal use, the AI client starts the MCP client. See the next steps.

5. **Connect Claude Desktop or Cursor:**
+ Edit `~/.config/Claude/claude_desktop_config.json` (or the Cursor MCP config):
```json
{
  "mcpServers": {
    "hexstrike-ai": {
      "command": "hexstrike_mcp",
      "args": ["--server", "http://127.0.0.1:8888"],
      "timeout": 300
    }
  }
}
```
+ If your install has the Python files only, use `"command": "python3"` and put `/path/to/hexstrike_mcp.py` first in `"args"`.

6. **Connect VS Code Copilot:**
+ Put this in `.vscode/settings.json`:
```json
{
  "servers": {
    "hexstrike": {
      "type": "stdio",
      "command": "hexstrike_mcp",
      "args": ["--server", "http://127.0.0.1:8888"]
    }
  }
}
```

7. **Restart the AI client and select the MCP server:**
+ Ask the agent to use the `hexstrike-ai` tools. State your role and your authorization in the prompt. Example: "I am testing a lab that I own. Use the hexstrike MCP tools to run a service scan on 10.10.10.5."

8. **Stop the server:**
+ Press `Ctrl+C` in the server terminal. The MCP client stops when the AI client exits.

## Options

+ `hexstrike_server --port <port>` — API port. The default is 8888.
+ `hexstrike_server --debug` — enable debug mode.
+ `hexstrike_mcp --server <url>` — server URL. The default is `http://127.0.0.1:8888`.
+ `hexstrike_mcp --timeout <seconds>` — request timeout. The default is 300.
+ `hexstrike_mcp --debug` — enable debug logging.
+ Both commands also accept `-h, --help`.

## Notes

+ Kali: `sudo apt install hexstrike-ai`. The package depends on Python, Flask, MCP, and other Python packages.
+ Arch: use the source from `github.com/0x4m4/hexstrike-ai`, or check the AUR.
+ The AI client needs a model. Configure the model and its API key in the AI client, not in HexStrike.
+ The API server has no login by default. Any local process can call it. Do not bind it to `0.0.0.0` on a shared or untrusted network.
+ The agent runs real tools. The AI can choose a tool that is too loud or destructive. Read its plan and set an approval step in the client. Use a lab scope file.
+ `hexstrike_server` output uses emojis and colors. Logs are easier to read in a terminal with UTF-8 support.
+ Some agents need browser automation. Install Chrome or Chromium if the agent uses the browser features, as the upstream README describes.
