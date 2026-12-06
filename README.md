# Gainflow plugin

Official plugin for [Gainflow](https://gainflow.ai): hard-to-get web data for AI agents. It bundles
Gainflow's hosted MCP server and the Gainflow agent skill, so a coding agent can:

- read current prices, stock, listings and auctions straight from a site, including bot-protected and JavaScript pages such as Allegro, Amazon, Walmart and Zillow (`scrape_url`)
- search the web, then read the pages that matter (`search_web`, `map_site`, `create_batch`, `create_crawl`)
- find local businesses with phone, email and website (`search_businesses`, `enrich_business`)
- look up official company records and financial statements in national registries (`search_registry_companies`, `get_registry_company`)
- pull a brand's logos, colors, fonts and a ready-to-paste `DESIGN.md` styleguide for any domain, with an optional merchant KYB/MCC audit (`lookup_brand`, `lookup_brands_batch`)
- watch pages for changes and manage the monitors by name, such as "stop watching python.org" (`create_monitor`, `delete_monitor` and related tools)

28 tools in total. Each tool description says when to use it, and every tool declares `readOnlyHint`,
`destructiveHint` and `openWorldHint`.
Full list: [docs.gainflow.ai/mcp-tools](https://docs.gainflow.ai/mcp-tools).

## Install

**Grok Build:** once the plugin is in the xAI marketplace, open
`/plugin` and pick Gainflow.

**Claude Code:**

```
/plugin install gainflow --marketplace JJJLabs/gainflow-plugin
```

**Any MCP client:** connect `https://mcp.gainflow.ai/mcp` (Streamable HTTP). Setup for Claude,
ChatGPT, Grok, Grok Bot, Claude Code and Grok Build: [docs.gainflow.ai/connect-ai-apps](https://docs.gainflow.ai/connect-ai-apps).

## Sign-in and credentials

The first tool call opens a browser sign-in (OAuth 2.1). Signing in creates a Gainflow account if you
don't have one. Where there is no browser, such as CI, send an API key from
[app.gainflow.ai/api-keys](https://app.gainflow.ai/api-keys) as `Authorization: Bearer gf_live_...`.
Tools spend credits from your Gainflow account; each tool description states its cost.

## Network endpoints

| Endpoint | Used for |
| --- | --- |
| `https://mcp.gainflow.ai/mcp` | The MCP server (all tools) |
| `https://worthy-gift-13.authkit.app` | OAuth sign-in (WorkOS AuthKit) |
| `https://api.gainflow.ai` | REST API named in the skill, for code that calls Gainflow directly |
| `https://img.gainflow.ai` | Logo CDN URLs returned by brand lookups |

The plugin ships no scripts, hooks or binaries: one MCP server entry and one skill.

## Links

- Docs: [docs.gainflow.ai](https://docs.gainflow.ai)
- Privacy policy: [gainflow.ai/privacy](https://gainflow.ai/privacy)
- Terms: [gainflow.ai/terms](https://gainflow.ai/terms)
- Official MCP Registry: `ai.gainflow/mcp`

## License

MIT
