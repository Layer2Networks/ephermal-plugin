# Ephermal plugin for Claude Code

Connect Claude Code to **your own servers** through [Ephermal](https://ephermal.net). Access is approved by you and runs end-to-end encrypted. There are no SSH keys for the agent to hold, and your servers keep every inbound port closed.

## Install

In Claude Code:

```
/plugin marketplace add Layer2Networks/ephermal-plugin
/plugin install ephermal@ephermal
```

Then type `/mcp`, choose **ephermal** and **Authenticate**. Your browser opens Ephermal: log in, choose what Claude may do on your servers (ask you each time, read-only commands, or anything), and click **Allow**. That is all: no code to type, nothing installed on your computer, and you stay connected. Try *"list my Ephermal servers"* or *"run uptime on web-01"*.

Each connected agent is listed separately in Ephermal under **Settings → AI agents**, where you can change its rule or disconnect it at any time.

## Other AI agents

Ephermal is a standard remote MCP server with sign-in. Add this address to your agent and authenticate when it asks:

```
https://staging.ephermal.net/mcp
```

- **Claude Code without the plugin:** `claude mcp add --transport http ephermal https://staging.ephermal.net/mcp`
- **Codex, Grok, Cursor and others:** add it as a remote (HTTP) MCP server in the agent's MCP settings.

## Only your own key

By default Ephermal signs each approved session for you. If you want every session signed by a key that stays on your own computer instead, use the local MCP server rather than this plugin:

```
claude mcp add ephermal -s user -- npx -y https://staging.ephermal.net/downloads/ephermal-mcp-0.5.0.tgz
```

Ephermal is in its staging preview at https://staging.ephermal.net.
