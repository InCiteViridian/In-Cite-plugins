# In-Cite for ChatGPT, Claude and Codex

In-Cite in your AI assistant: search 250M+ scholarly works, check claims and reference lists (with retraction flags), format citations in any style, and work with your In-Cite Library, uploaded documents, notes, systematic reviews and writing tools.

- MCP server: `https://www.in-cite.com/mcp` (streamable HTTP, OAuth 2.1 sign-in with your In-Cite account)
- 80 tools, 17 skills
- Guide: https://www.in-cite.com/integrations/ai-assistants

## Install

**Codex / ChatGPT (repo marketplace)**
```
codex plugin marketplace add InCiteViridian/In-Cite-plugins
```

**Claude Code**
```
/plugin marketplace add InCiteViridian/In-Cite-plugins
/plugin install in-cite@in-cite
```
or connect the server alone: `claude mcp add --transport http in-cite https://www.in-cite.com/mcp`

**Claude (web, desktop)**: Plugins → Add → Add custom connector → `https://www.in-cite.com/mcp`

**ChatGPT (web)**: Plugins → + → Add custom MCP server → `https://www.in-cite.com/mcp`, OAuth

## Layout
```
.agents/plugins/marketplace.json    ChatGPT / Codex marketplace
.claude-plugin/marketplace.json     Claude marketplace
plugins/in-cite/
  plugin.json  mcp.json             portable manifest + MCP server (OpenAI plugin format)
  .codex-plugin/plugin.json         older Codex manifest
  .claude-plugin/plugin.json        Claude manifest
  .mcp.json                         MCP server for Claude / older Codex
  skills/                           17 skills
  assets/                           icon and logo
```

Searching, formatting and reference checks work without an account. Tools that use your account count against your In-Cite plan, exactly as on the website.

MIT licence. In-Cite is independent and not affiliated with OpenAI or Anthropic.
