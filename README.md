# agent-plugins

Public Tau Balance **Agent Plugin** repo for customer-facing environments.

## What this repo is

App-core deploy stamps one folder per environment under `envs/<env>/`.
Each of those folders is an installable Agent Plugin (Cursor / Claude Code).
The repository root is **not** the plugin.

## What to install

Install the `envs/<env>/` folder for your environment (the directory that contains `plugin.json`).
There is no separate npm/pip/zip package; the folder is the plugin.

When no `envs/` folders appear yet, that environment has not been stamped by an app-core deploy.

## What is inside `envs/<env>/`

- `plugin.json` / `.claude-plugin/plugin.json` — plugin metadata
- `mcp.json` / `.mcp.json` — MCP URL for that environment
- `agents.md` — setup notes for hosts that read agents.md
- `skills/connect-grover-mcp/` — thin pointer to use live MCP tools
- `README.md` — short install notes for that env

## How to connect

1. **Recommended:** install the `envs/<env>/` folder as an Agent Plugin, then finish browser OAuth.
2. **Alternative:** add MCP directly (no plugin) using the MCP URL in that folder's `mcp.json`.

After connect, use MCP tools for guides and workflows. The thin skill files are setup pointers only.
