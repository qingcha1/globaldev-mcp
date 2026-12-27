# GlobalDev MCP Server

[![Listed on MCPMails](https://mcpmails.com/directory/badge/globaldev.svg)](https://mcpmails.com/directory/globaldev)

[![MCP](https://img.shields.io/badge/MCP-streamable--http-blue)](https://globaldev.store/mcp-server)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A free, read-only remote MCP server that lets AI assistants search **newly launched websites** on freshly registered domains (SaaS, AI tools, shops, startups), see which niches are rising, and read weekly launch reports. Data comes from [GlobalDev](https://globaldev.store), updated daily.

中文简介：GlobalDev 新站雷达的远程 MCP 服务。免费、只读、无需注册，可让 AI 助手查询每天新上线的网站、热门领域和每周报告。说明页：<https://globaldev.store/mcp-server>

## Remote URL

```
https://globaldev.store/mcp
```

Transport: Streamable HTTP. No API key. Limit: 60 requests per minute per IP.

## Setup

**Claude Code**

```
claude mcp add --transport http globaldev https://globaldev.store/mcp
```

**Claude Desktop** (`claude_desktop_config.json`, via `mcp-remote`)

```json
{
  "mcpServers": {
    "globaldev": { "command": "npx", "args": ["-y", "mcp-remote", "https://globaldev.store/mcp"] }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "globaldev": { "url": "https://globaldev.store/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "globaldev": { "type": "http", "url": "https://globaldev.store/mcp" } } }
```

**Windsurf** (`~/.codeium/windsurf/mcp_config.json`)

```json
{ "mcpServers": { "globaldev": { "serverUrl": "https://globaldev.store/mcp" } } }
```

## Tools

All tools are read-only. Results include a `page` link to the matching page on globaldev.store.

| Tool | Parameters | What it does |
| --- | --- | --- |
| `search_sites` | `query`, `category`, `audience`, `model`, `tld`, `payment`, `lang`, `registered_from`, `registered_to`, `niche`, `collection`, `min_quality`, `sort`, `page`, `page_size`, `locale` (all optional) | Search new websites, newest first or by quality |
| `get_site` | `domain` (required), `locale` | Details for one site plus similar sites |
| `list_niches` | `rising`, `limit` | Niche keywords by 7-day count or growth |
| `get_niche` | `keyword` (required) | 7-day count, growth, 30-day daily series |
| `list_categories` | none | The 12 categories with counts |
| `weekly_report` | `week` (e.g. `2026-W50`, empty = latest) | Weekly totals, top TLDs, hot niches, highlights |
| `get_stats` | none | Sites found, domains tracked, today's additions |

## Example questions

- "Find new AI tools launched this week that accept Stripe."
- "Which niches grew fastest in the last 7 days?"
- "Show the latest weekly launch report."
- "Search new `.ai` sites in the devtools category with quality 2 or higher."

## Links

- Website: <https://globaldev.store>
- Setup page: <https://globaldev.store/mcp-server>
- Registry metadata: [`server.json`](server.json)

## License

MIT
