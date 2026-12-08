# Tau Balance Agent Plugins

Public plugins for customer-facing environments. GitHub repo: `tau-balance/agent-plugins`.

Each environment has its own install id. Do not reuse one id across environments.

| Environment | Install id | Shown as |
| --- | --- | --- |
| dev | `tau-balance-agent-dev` | Tau Balance (dev) |
| alpha | `tau-balance-agent-alpha` | Tau Balance (alpha) |
| prod | `tau-balance-agent-prod` | Tau Balance (prod) |

Marketplace name for Claude Code commands: `tau-balance-agents`

No environment folder is published here yet. After app-core deploy stamps `envs/<env>/`, use that folder's install id. The folder is the plugin. There is no separate download.

## Claude Code (commands)

```
/plugin marketplace add tau-balance/agent-plugins
/plugin install tau-balance-agent-<env>@tau-balance-agents
```

Replace `<env>` with the folder name (`dev`, `alpha`, or `prod`). Finish browser OAuth after install.

## Claude.ai / Claude Desktop (manual)

Slash commands are not available in the connector UI.

1. Add marketplace: `tau-balance/agent-plugins` (the repository, not an `envs/<env>` folder URL).
2. Install the plugin shown as Tau Balance (`<env>`).
3. Finish browser OAuth.

## Cursor / Grok Build (manual)

No plugin command. Add a remote MCP server (streamable HTTP) using the URL in that environment's `mcp.json`, then finish browser OAuth.

## ChatGPT (manual)

No plugin command. Settings, Connectors, custom connector. Name it Tau Balance (`<env>`). Paste the MCP URL from `mcp.json`. Choose OAuth and leave Client ID and Client secret empty. The URL must be public HTTPS.

## Inside `envs/<env>/`

- `plugin.json` name is `tau-balance-agent-<env>`
- `mcp.json` server key is `tau-balance`
- `agents.md` repeats these host steps
- `skills/connect-tau-balance-mcp/`

Open /agent-setup in the Tau Balance app for the same steps for the environment you are signed into.
