# Ephermal plugin for Claude Code

Connect Claude Code to **your own servers** through [Ephermal](https://ephermal.net). Access is approved by you and runs end-to-end encrypted. There are no SSH keys for the agent to hold, and your servers keep every inbound port closed.

## Install

In Claude Code:

```
/plugin marketplace add Layer2Networks/ephermal-plugin
/plugin install ephermal@ephermal
```

Then ask Claude to **sign in to Ephermal**. It shows a link and a code. Open the link, log in, type the code and click **Connect**. Then try *"list my Ephermal servers"*.

You can see and disconnect connected agents at any time in Ephermal under **Settings → AI agents**.

## Other AI agents

The plugin runs the [`ephermal-mcp`](https://www.npmjs.com/package/ephermal-mcp) MCP server, which you can also add directly:

- **Claude Code:** `claude mcp add ephermal -s user -- npx -y ephermal-mcp`
- **Codex:** `codex mcp add ephermal -- npx -y ephermal-mcp`
- **Grok, Cursor and others:** `{ "mcpServers": { "ephermal": { "command": "npx", "args": ["-y", "ephermal-mcp"] } } }`

Ephermal is in its staging preview at https://staging.ephermal.net.
