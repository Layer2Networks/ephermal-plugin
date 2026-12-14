---
name: ephermal
description: Use when the user wants to see, check or work on their own servers through Ephermal (for example "list my servers", "is web-01 online", "sign in to Ephermal").
---

# Ephermal

Ephermal gives you private access to the user's own servers. Access is approved by the user and is end-to-end encrypted.

1. If a tool says you are not signed in, call `sign_in`. Show the user the link and the code exactly as given, and ask them to open the link, type the code and click Connect. Then try again.
2. Use `servers_list` to see the user's servers, whether each is online, and their targets.
3. Never ask the user for SSH keys, passwords or other secrets. Ephermal does not need them.
4. If no servers are listed, tell the user to add one in Ephermal under **Servers → Add a server**.
