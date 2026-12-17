# Tau Balance (alpha)

Install id: `tau-balance-agent-alpha`
Marketplace: `tau-balance-agents`
GitHub repo: `tau-balance/agent-plugins`
Plugin folder: `https://github.com/tau-balance/agent-plugins/tree/main/envs/alpha`

Install ids use `tau-balance-agent-<env>` and stay unique per environment. This folder is `alpha` only. Do not list other environments here until they are stamped in this repository.

## Claude Code (commands)

```
/plugin marketplace add tau-balance/agent-plugins
/plugin install tau-balance-agent-alpha@tau-balance-agents
```

Then finish browser OAuth.

Manual: `/mcp`, add `https://alpha.api.taubalance.com/mcp` if it is missing, choose Authenticate, approve on the consent page.

## Claude.ai / Claude Desktop

Commands are not available in the connector UI.

1. Add marketplace: `tau-balance/agent-plugins` (the repository, not the `envs/` folder URL).
2. Install `Tau Balance (alpha)` (`tau-balance-agent-alpha`).
3. Finish browser OAuth.

Manual MCP: Settings, Connectors, Add custom connector. Name it `Tau Balance (alpha)`. Paste `https://alpha.api.taubalance.com/mcp`. Choose Sign in now and Register automatically.

## Grok terminal (commands)

```
grok plugin marketplace add tau-balance/agent-plugins
grok plugin install tau-balance-agent-alpha --trust
```

MCP only:

```
grok mcp add --transport http tau-balance https://alpha.api.taubalance.com/mcp
```

A private repo uses your own git credentials. Finish browser OAuth.

## Grok Build desktop (manual)

Import `tau-balance/agent-plugins` as a team marketplace under Dashboard, Plugins & MCPs, then install `Tau Balance (alpha)` from Customize. This plugin is not on the public Grok Build marketplace, so `/add-plugin` will not find it there.

MCP: add a remote server (streamable HTTP) at `https://alpha.api.taubalance.com/mcp`, then finish browser OAuth.

## ChatGPT

No install command. Open Plugins, choose the plus button, then Add custom MCP server. Name it `Tau Balance (alpha)`. Paste `https://alpha.api.taubalance.com/mcp`. Choose OAuth and leave Client ID and Client secret empty. Create it as a plugin and install it. In a chat, type `@` and select it. The URL must be public HTTPS.

## Gemini CLI (commands)

```
gemini mcp add --transport http tau-balance https://alpha.api.taubalance.com/mcp
```

If the browser does not open, run `/mcp auth tau-balance`, then finish the consent page.

`gemini extensions install` does not apply. This repo is not a Gemini extension.

## Gemini app (manual)

On gemini.google.com: Settings, Connected Apps, Add a custom app. Paste `https://alpha.api.taubalance.com/mcp`. Leave Client ID empty, then Next. In a chat, type `@` and select the custom app.

Use a personal Google account with History on. Google currently offers this in English for people in the US.

## Advisor

For client scenarios or profiles, choose Advisor on the consent page. Only Advisor can read or update client data.
