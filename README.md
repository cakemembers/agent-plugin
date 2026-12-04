# CAKE agent plugin

Shop [CAKE](https://cakemembers.com) from your AI agent. This plugin connects
the CAKE member MCP server and adds two skills:

- `cake-search` teaches the agent to search CAKE well: which filters to use
  and how to present results.
- `cake-membership` teaches it how membership works for a member: CAKE Cards,
  the wallet, minimum spend, Insider Status, hotCAKEs, and when to send someone
  to concierge.

In hosts that render **MCP Apps** (Claude, ChatGPT, VS Code), recommendations
appear as CAKE's product grid right in the conversation. Tap a product to open
its full product page with gallery, sizes, your member price and a Shop link.

One repo, two skills, one MCP server, packaged for every host:

| Host | Reads |
|---|---|
| Claude Code / Claude | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` |
| OpenAI Codex / ChatGPT, and any [Agent Plugins](https://agent-plugins.org) host | `plugin.json`, `mcp.json`, `.agents/plugins/marketplace.json` |
| Google Antigravity | `.antigravity-plugin/plugin.json`, `mcp_config.json` |
| Gemini CLI | `gemini-extension.json` |
| All of them | `skills/cake-search/`, `skills/cake-membership/` |

Every host connects to `https://cakemembers.com/mcp` and signs you in with
your CAKE account through OAuth. No API key is needed. **It works for paid
CAKE members with an active membership**; Guest accounts and lapsed
memberships are refused with a message saying how to upgrade or renew. The server acts only as
you and is read-only.

## Install

### Claude Code
```
/plugin marketplace add cakemembers/agent-plugin
/plugin install cake@cake
```

### Claude (web / desktop)
Go to **Settings → Connectors → Add custom connector** and enter
`https://cakemembers.com/mcp`. Then upload `skills/cake-search` and `skills/cake-membership` under
**Settings → Capabilities → Skills**.

### OpenAI Codex
```
codex plugin marketplace add cakemembers/agent-plugin
```
Then open `/plugins` and install **cake**. To use only the MCP server:
```
codex mcp add cake --url https://cakemembers.com/mcp
codex mcp login cake
```
and copy both folders in `skills/` into `~/.agents/skills/`.

### ChatGPT
Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
Use the URL `https://cakemembers.com/mcp` with OAuth authentication, then **Create as a plugin**.
Start a chat and pick it with `@`.

### Google Antigravity
```
agy plugin install https://github.com/cakemembers/agent-plugin
```
Then authenticate the `cake` server under **Customizations → Installed →
MCP Servers**.

### Gemini CLI
```
gemini extensions install https://github.com/cakemembers/agent-plugin
```
The CLI finds the sign-in flow on first use. Run `/mcp auth cake` to sign in again.

## Try it

- "Find me gifts for my mom under $200 on CAKE"
- "Black Theory dress for a work dinner, under $300"
- "What's new in shoes this month?"
- "Where do my CAKE Cards go furthest?"
- "How does minimum spend work on a CAKE Card?"
- "My CAKE Card code didn't work, what do I do?"

## What's inside

```
skills/cake-search/
  SKILL.md                     How to search and recommend from CAKE
  references/catalog-map.md    Category values, collection slugs, colours
  references/examples.md       Worked requests
skills/cake-membership/
  SKILL.md                     CAKE Cards, wallet, pricing, concierge
plugin.json, mcp.json          Agent Plugins v1 (OpenAI and other portable hosts)
.agents/plugins/               Codex marketplace
.claude-plugin/, .mcp.json     Claude Code
.antigravity-plugin/,
mcp_config.json                Antigravity
gemini-extension.json          Gemini CLI
```

## Development

**The MCP server URL lives in five files.** Change them together:
`mcp.json`, `.mcp.json`, `mcp_config.json`, `gemini-extension.json` (`httpUrl`),
and the Claude/ChatGPT connector URL in this README.

**Testing against a preview deploy.** Swap in
`https://cake-git-<branch>.preview.cakemembers.com/mcp`. Previews use CAKE's
dev sign-in, so use a staging member account.

**Membership mechanics.** `cake-membership` describes how offers behave for a
member. It follows CAKE's offer resolution rules; when those change, update the
skill. This repo is public: keep internal strategy, partner terms and fees out.

**Releasing.** Bump `version` in `plugin.json`, `.claude-plugin/plugin.json`,
`.antigravity-plugin/plugin.json` and `gemini-extension.json`.
