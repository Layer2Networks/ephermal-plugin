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
https://app.ephermal.net/mcp
```

- **Claude Code without the plugin:** `claude mcp add --transport http ephermal https://app.ephermal.net/mcp`
- **Codex, Grok, Cursor and others:** add it as a remote (HTTP) MCP server in the agent's MCP settings.

## Only your own key

By default Ephermal signs each approved session for you. If you want every session signed by a key that stays on your own computer instead, use the local MCP server rather than this plugin:

```
claude mcp add ephermal -s user -e EPHERMAL_URL=https://app.ephermal.net -- npx -y https://app.ephermal.net/downloads/ephermal-mcp-0.6.2.tgz
```

Ask it to sign in to Ephermal, then to list your servers: it creates your key on this computer (and a recovery key to keep offline) and asks to move your account's approvals to it, showing the key's fingerprint. In Ephermal, open **Settings → Who approves sessions**, check the fingerprint is the same, and confirm with your authenticator code (if it differs, choose **This wasn't me**). Then turn on **Settings → Who approves sessions → Use only my own key**, and list your servers once more: your servers then refuse anything Ephermal signs.

Sign up or log in at https://app.ephermal.net.
