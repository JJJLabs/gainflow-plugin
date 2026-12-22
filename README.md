# Gainflow plugin

For the latest installation instructions, see [gainflow-ai/gainflow-plugin](https://github.com/gainflow-ai/gainflow-plugin#install).

Official plugin for [Gainflow](https://gainflow.ai): live web data for AI agents. It bundles
Gainflow's hosted MCP server and the Gainflow agent skill, so a coding agent can:

- read current prices, stock, listings and auctions straight from a store or marketplace page, including JavaScript pages and PDFs (`scrape_url`)
- search the web, then read the pages that matter (`search_web`, `map_site`, `create_batch`, `create_crawl`)
- pull a brand's logos, colors, fonts and a ready-to-paste `DESIGN.md` styleguide for any domain, with an optional merchant KYB/MCC audit (`lookup_brand`, `lookup_brands_batch`)
- watch a page for a change described in plain words (a price, a release, a status), preview the current values before saving, send alerts to the email addresses, Slack channels, Telegram chats or webhooks set up in the Gainflow console, and manage the monitors by name, such as "stop watching python.org" (`create_monitor`, `list_destinations`, `update_monitor`, `delete_monitor` and related tools)

23 tools in total. Each tool description says when to use it, and every tool declares `readOnlyHint`,
`destructiveHint` and `openWorldHint`.
Full list: [docs.gainflow.ai/mcp-tools](https://docs.gainflow.ai/mcp-tools).

Want to see what the agent gets before connecting it? [Compare a web page with its Markdown](https://gainflow.ai/tools/website-to-markdown) or [preview a company logo by domain](https://gainflow.ai/tools/logo-api). For a recurring task, the [price alert guide](https://docs.gainflow.ai/guides/price-change-webhook) shows how to test the rule before starting a monitor.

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
Tools spend credits from your Gainflow account; each tool description states its cost. The Free plan gives 1,000 credits a month, without a card.

## Network endpoints

| Endpoint | Used for |
| --- | --- |
| `https://mcp.gainflow.ai/mcp` | The MCP server (all tools) |
| `https://worthy-gift-13.authkit.app` | OAuth sign-in (WorkOS AuthKit) |
| `https://api.gainflow.ai` | REST API named in the skill, for code that calls Gainflow directly |
| `https://img.gainflow.ai` | Logo images: brand lookups return ready URLs; your own URLs need the free publishable token (`gf_pub_...`) from [API keys](https://app.gainflow.ai/api-keys) |

The plugin ships no scripts, hooks or binaries: one MCP server entry and one skill.

## Links

- Docs: [docs.gainflow.ai](https://docs.gainflow.ai)
- Privacy policy: [gainflow.ai/privacy](https://gainflow.ai/privacy)
- Terms: [gainflow.ai/terms](https://gainflow.ai/terms)
- Official MCP Registry: `ai.gainflow/mcp`

## License

MIT
