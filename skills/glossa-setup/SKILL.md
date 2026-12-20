---
name: glossa-setup
description: Connect an agent or IDE to Glossa and fix it when the tools do not appear — the hosted MCP server with browser sign-in, manual MCP setup in Claude Code, Codex, Cursor and other hosts, and 401, 403 and wrong-workspace troubleshooting. Use for connection and sign-in problems; do not use for translation work once connected (glossa).
---

# Connecting to Glossa

The plugin connects one hosted MCP server, `glossa`
(`https://getglossa.dev/api/mcp`, Streamable HTTP). Every Glossa op is a tool
on it, with the same name the dashboard and the docs use.

## Plugin installs: sign in with your browser

The plugin does no authentication itself. Use any tool: the agent opens a
Glossa sign-in in the browser and keeps the connection; the person approves
access to their workspace there. In Claude Code, `/mcp` shows the connection
(`plugin:glossa:glossa`) and signs in again if needed. Codex, Cursor and the
Claude and ChatGPT apps sign in the same way from their connector settings.

Never ask for a key in the conversation. For terminals, CI pipelines and
machines without a browser, point the person to the
[docs](https://getglossa.dev/docs?ref=plugin); they set that up themselves.

## Manual MCP setup

Claude Code:

```bash
claude mcp add --transport http glossa https://getglossa.dev/api/mcp
```

Then `/mcp` → authenticate. Other hosts (`.cursor/mcp.json`, Codex
`config.toml`, Claude Desktop) take the same URL as an HTTP server and sign in
with the browser the same way. The
[MCP docs](https://getglossa.dev/docs/mcp?ref=plugin#manual) cover hosts
without browser sign-in.

## Troubleshooting

- **No `glossa` tools**: the server is not connected or signed in; open `/mcp` and authenticate, then restart the host if tools still do not list.
- **401**: the sign-in expired or was revoked; authenticate again from `/mcp` or the host's connector settings.
- **403**: the op needs an owner or admin (workspace settings, billing); ask a workspace admin.
- **Wrong workspace**: `get_workspace` shows which workspace the connection belongs to; sign in again and pick the other workspace.
