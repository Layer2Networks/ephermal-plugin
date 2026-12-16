---
name: ephermal
description: Use when the user wants to see, check or work on their own servers through Ephermal (for example "list my servers", "is web-01 online", "run uptime on web-01").
---

# Ephermal

Ephermal gives you private access to the user's own servers. Every command runs under the rule the user chose for this agent, and the session to the server is end-to-end encrypted.

1. If the Ephermal tools are missing or say you are not signed in, tell the user to type `/mcp`, choose **ephermal**, then **Authenticate**. A browser page opens: they log in, pick what you may do, and click **Allow**. This is needed once per computer.
2. Use `servers_list` to see the user's servers, whether each is online, and their targets.
3. Use `run_command` to run one shell command on a server. Say exactly what you will run and why before calling it. If it returns an approval link, show it to the user, then call `run_command` again with the same command and the `approval_id` it gave to wait for their answer.
4. Commands get no input, so they must not prompt (use `-y`, `--yes` or `sudo -n`).
5. Never ask the user for SSH keys, passwords or other secrets. Ephermal does not need them.
6. If no servers are listed, tell the user to add one in Ephermal under **Servers → Add a server**.
