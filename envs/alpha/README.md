# Tau Balance (alpha)

Install id: `tau-balance-agent-alpha`
Marketplace: `tau-balance-agents`
Add marketplace repo: `tau-balance/agent-plugins` (not this folder URL).

Claude Code:

```
/plugin marketplace add tau-balance/agent-plugins
/plugin install tau-balance-agent-alpha@tau-balance-agents
```

Claude.ai / Desktop: Add marketplace `tau-balance/agent-plugins`, then install Tau Balance (alpha).

Grok terminal:

```
grok plugin marketplace add tau-balance/agent-plugins
grok plugin install tau-balance-agent-alpha --trust
```

Grok Build desktop: import that repo as a team marketplace, then install Tau Balance (alpha) from Customize.

ChatGPT: Plugins, Add custom MCP server, name it Tau Balance (alpha), paste `https://alpha.api.taubalance.com/mcp`, then install the plugin.

Gemini CLI:

```
gemini mcp add --transport http tau-balance https://alpha.api.taubalance.com/mcp
```

Gemini app: Settings, Connected Apps, Add a custom app, paste the same MCP URL.

Folder URL: `https://github.com/tau-balance/agent-plugins/tree/main/envs/alpha`
Open /agent-setup in the Tau Balance app for the same steps.
