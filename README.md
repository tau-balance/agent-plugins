# Tau Balance Agent Plugins

Public plugins for customer-facing environments. GitHub repo: `tau-balance/agent-plugins`.

Each environment has its own install id. Do not reuse one id across environments.

| Environment | Install id | Shown as |
| --- | --- | --- |
| dev | `tau-balance-agent-dev` | Tau Balance (dev) |
| alpha | `tau-balance-agent-alpha` | Tau Balance (alpha) |
| prod | `tau-balance-agent-prod` | Tau Balance (prod) |

Marketplace name for Claude Code: `tau-balance-agents`

No environment folder is published here yet. After app-core deploy stamps `envs/<env>/`, use that folder's install id and the MCP URL in its `mcp.json`. The folder is the plugin. There is no separate download. Finish browser OAuth after every path.

## Claude Code (commands)

```
/plugin marketplace add tau-balance/agent-plugins
/plugin install tau-balance-agent-<env>@tau-balance-agents
```

## Claude.ai / Claude Desktop (manual)

Add marketplace `tau-balance/agent-plugins` (the repository, not an `envs/<env>` folder URL), then install Tau Balance (`<env>`).

## Grok terminal (commands)

```
grok plugin marketplace add tau-balance/agent-plugins
grok plugin install tau-balance-agent-<env> --trust
```

## Grok Build desktop (manual)

Import the repo as a team marketplace, then install the plugin from Customize.

## ChatGPT (manual)

Plugins, Add custom MCP server. Name it Tau Balance (`<env>`). Paste the MCP URL. Choose OAuth and leave Client ID and Client secret empty. Install the plugin, then type `@` in a chat.

## Gemini CLI (commands)

```
gemini mcp add --transport http tau-balance <mcp-url>
```

## Gemini app (manual)

Settings, Connected Apps, Add a custom app. Paste the MCP URL. Leave Client ID empty. Use a personal Google account with History on.

Open /agent-setup in the Tau Balance app for the same steps for the environment you are signed into.
