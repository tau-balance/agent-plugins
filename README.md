# agent-plugins

Public Tau Balance Agent Plugins for customer-facing environments.

## Install

Use a folder under `envs/`, not this repo root. Each `envs/<env>/` directory that contains `plugin.json` is the plugin. There is no separate download.

If `envs/` is empty, that environment has not been stamped by an app-core deploy yet.

Use the folder URL as the Agent Plugin install target in Cursor or Claude Code, or open `/agent-setup` in the app and follow the prompt. Then finish browser OAuth.

MCP only: read the URL from that folder's `mcp.json`.

## Inside `envs/<env>/`

- `plugin.json` / `.claude-plugin/plugin.json`
- `mcp.json` / `.mcp.json`
- `agents.md`
- `skills/connect-grover-mcp/`
- `README.md`

After connect, use MCP tools for guides. Files under `skills/` are setup pointers only.
