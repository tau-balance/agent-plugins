# Tau Balance Agent Plugins

Public plugins for customer-facing environments. GitHub repo: `tau-balance/agent-plugins`.

Internal environments publish to `tau-balance/grover-agent-plugins`. This README only lists folders that exist under `envs/` here.

Install ids use `tau-balance-agent-<env>` and stay unique per environment.

Marketplace name for Claude Code: `tau-balance-agents`

| Environment | Install id | Shown as |
| --- | --- | --- |
| alpha | `tau-balance-agent-alpha` | Tau Balance (alpha) |

Only environments in that table are stamped here. Finish browser OAuth after install.

## Claude Code (commands)

```
/plugin marketplace add tau-balance/agent-plugins
/plugin install tau-balance-agent-alpha@tau-balance-agents
```

Use the install id from the table for another stamped environment. Example above is `alpha`.

## Claude.ai / Claude Desktop (manual)

1. Add marketplace: `tau-balance/agent-plugins` (the repository, not an `envs/` folder URL).
2. Install `Tau Balance (alpha)` (`tau-balance-agent-alpha`), or another row from the table.
3. Finish browser OAuth.

## Grok terminal (commands)

```
grok plugin marketplace add tau-balance/agent-plugins
grok plugin install tau-balance-agent-alpha --trust
```

MCP only: read the URL from [`envs/alpha/mcp.json`](./envs/alpha/mcp.json).

## Grok Build desktop (manual)

Import `tau-balance/agent-plugins` as a team marketplace under Dashboard, Plugins & MCPs, then install `Tau Balance (alpha)` from Customize.

## ChatGPT (manual)

Plugins, Add custom MCP server. Name it from the table. Paste the MCP URL from `envs/<env>/mcp.json`. Choose OAuth and leave Client ID and Client secret empty. Create it as a plugin and install it.

## Gemini CLI (commands)

```
gemini mcp add --transport http tau-balance <mcp-url-from-envs/alpha/mcp.json>
```

## Gemini app (manual)

Settings, Connected Apps, Add a custom app. Paste the MCP URL from that environment's `mcp.json`. Leave Client ID empty. Use a personal Google Account with History on.

## Inside `envs/<env>/`

- `plugin.json` name is `tau-balance-agent-<env>`
- `mcp.json` server key is `tau-balance`
- `agents.md` repeats host steps for that environment only
- `skills/connect-tau-balance-mcp/`
