---
name: gainflow
description: "Use Gainflow to fetch structured web data for AI agents and applications: scrape JS/SPA pages or PDFs to clean Markdown, metadata, images, and JSON, search the live web, look up brand profiles (logos, colors, fonts), map and crawl sites, run large async batches, monitor website changes with HMAC webhooks, and search or enrich local businesses. Use whenever the user integrates Gainflow, asks for web scraping, web search, brand lookup, page monitoring, crawling, structured extraction, or calls https://api.gainflow.ai or https://mcp.gainflow.ai/mcp."
---

# Gainflow

Gainflow delivers hard-to-get web data to builders and AI agents through a single REST API (`https://api.gainflow.ai`), official TypeScript and Python SDKs, webhooks, and a hosted MCP server (`https://mcp.gainflow.ai/mcp`).

- **Docs:** https://docs.gainflow.ai
- **OpenAPI:** `https://api.gainflow.ai/openapi.json` (also `https://api.gainflow.ai/openapi.yaml`)
- **Pricing:** `https://gainflow.ai/pricing`; live plans and packs at `GET https://api.gainflow.ai/v1/billing/prices` (no key)
- **API Base URL:** `https://api.gainflow.ai`
- **Hosted Logo CDN (Clearbit drop-in):** `https://img.gainflow.ai/{domain}` (free with attribution to `https://gainflow.ai`; attribution-free on paid plans starting at $19/mo)
- **Hosted MCP Server (Streamable HTTP, OAuth 2.1 + Bearer):** `https://mcp.gainflow.ai/mcp` (listed in the official MCP Registry as `ai.gainflow/mcp`)

## 1. Authentication

All API endpoints accept either an API key (`gf_live_*`) or a WorkOS OAuth 2.1 JWT in the `Authorization` header:

```bash
export GAINFLOW_API_KEY="gf_live_..."
```

```bash
curl -sS https://api.gainflow.ai/v1/account/balance \
  -H "Authorization: Bearer $GAINFLOW_API_KEY"
```

Pass `Idempotency-Key: <unique-id>` on paid `POST` endpoints (`/v1/scrape`, `/v1/map`, `/v1/search`, `/v1/brands/lookup`, `/v1/businesses/search`, `/v1/businesses/{id}/enrich`) to safely retry without double-charging credits (24 h window; reusing a key with a different payload returns `409 CONFLICT`). Paid endpoints also return `meta.credits_remaining` and the `X-Credits-Remaining` header.

## 2. Connect via MCP (fastest for AI assistants)

Connect Claude Code, Grok Build, Codex, OpenCode, or ChatGPT directly to `https://mcp.gainflow.ai/mcp` (supports browser OAuth 2.1 or `Authorization: Bearer $GAINFLOW_API_KEY`):

```bash
# Claude Code
claude mcp add --transport http gainflow https://mcp.gainflow.ai/mcp
```

### Hosted MCP Tools (26 tools)

| Tool                                                                                     | Purpose                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scrape_url`                                                                             | Scrape a URL or PDF to Markdown, metadata, images, CSS `parse`, LLM `extract`, or browser render                                                                                               |
| `map_site`                                                                               | Fast sitemap and link discovery on a domain                                                                                                                                                    |
| `search_web`                                                                             | Search the live web with domain, freshness and `category` filters, optional inline Markdown scraping                                                                                           |
| `lookup_brand` / `lookup_brands_batch`                                                   | On-the-fly brand logos, UI styleguide tokens (JSON or `format: "design_md"`), firmographics, and optional KYB/MCC/NAICS audit                                                                  |
| `create_batch` / `get_batch` / `cancel_batch`                                            | Scrape up to 1,000 URLs asynchronously with cursor pagination and instant cancel                                                                                                               |
| `create_crawl` / `get_crawl` / `cancel_crawl`                                            | Recursively crawl a site with depth, path, subdomain, and query filters                                                                                                                        |
| `create_monitor` / `list_monitors` / `get_monitor` / `update_monitor` / `delete_monitor` | Manage scheduled website monitors (`text`, CSS `json`, or `semantic` prompt diffs)                                                                                                             |
| `run_monitor` / `list_monitor_events`                                                    | Trigger an immediate on-demand monitor check and inspect recorded diff history                                                                                                                 |
| `preview_monitor_page` / `list_monitor_recipes` / `resolve_monitor_recipe`               | Preview a page with its watchable elements (1 credit, 2 with Stealth), list the 10 ready monitor setups, and turn a site, @handle or owner/repo into watch URLs with a monthly credit estimate |
| `search_businesses` / `get_business` / `enrich_business`                                 | Search local businesses (PostGIS radius, status, rating, reviews) and enrich website contacts                                                                                                  |
| `get_account_balance` / `get_account_usage`                                              | Inspect remaining credits and ledger history                                                                                                                                                   |

## 3. Official SDKs (TypeScript & Python)

Both SDKs read `GAINFLOW_API_KEY` from the environment automatically and retry transient `408`/`429`/`502`/`503`/`504` responses with backoff.

### TypeScript / JavaScript (`gainflow-ai`)

```bash
npm install gainflow-ai
```

```ts
import GainflowClient from "gainflow-ai"

const gf = new GainflowClient()

const page = await gf.scrape({
  url: "https://news.ycombinator.com",
  formats: ["markdown", "images"],
  parse: { titles: ".titleline > a" },
})

const search = await gf.search({
  query: "Fastify Node.js documentation",
  category: "developer",
  limit: 5,
})

const brand = await gf.brands.get("stripe.com", {
  include: ["styleguide", "kyb"],
})
```

### Python (`gainflow` - sync & async)

```bash
pip install gainflow
```

```python
from gainflow import GainflowClient

with GainflowClient() as gf:
    page = gf.scrape("https://news.ycombinator.com", formats=["markdown"])
    results = gf.search("Fastify Node.js documentation", category="developer", limit=5)
    brand = gf.brands.get("stripe.com", include=["styleguide", "kyb"])
```

For async code use `async with AsyncGainflowClient() as gf: await gf.scrape(...)`.

## 4. Choosing the Right Endpoint, Cache Defaults & Credit Rules

| Need                                                  | Endpoint                                                                                    | Credits & Cache Rules                                                                                                                                                                                                                                                                                                     |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Single page, SPA, PDF, CSS parse, or LLM JSON extract | `POST /v1/scrape`                                                                           | **24 h default cache (`max_age_sec: 86400`)**: `1` credit (live, cache HIT <20 ms, or responded blocked/403/404 page); `2` credits with Stealth Browser on a protected site; `0` credits only if the site never answers; `+4` credits for `extract`; `+1` credit/page for PDF `ocr` (auto up to 20 pages, force up to 50) |
| Live web search (+ optional inline scrape)            | `POST /v1/search`                                                                           | **15 min default cache (`max_age_sec: 900`)**: `2` credits (live or cache HIT; returns up to `2,000`-char Markdown excerpts + `published_at`, optional `language`, `max_snippet_chars` & `category`) + `1` credit per scraped result (`scrape_options`, max 5)                                                            |
| Brand, UI styleguide, `DESIGN.md` & KYB/MCC/NAICS     | `GET /v1/brands/{domain}`, `POST /v1/brands/lookup`, `POST /v1/brands/batch`                | **30-day default cache (`max_age_sec: 2592000` in Redis + Postgres)**: `1` credit for Brand + Styleguide (pass `format=design_md` for raw `text/markdown` `DESIGN.md`), `2` credits with `include=styleguide,kyb` (NAICS 2022, PKD 2025, SIC, MCC + risk tier, ToS/refund compliance, verbatim quote)                     |
| Hosted Logo CDN (Clearbit 15s drop-in)                | `GET https://img.gainflow.ai/{domain}` (`GET /v1/brands/{domain}/logo`)                     | **0 credits, no API key**, Cloudflare edge cached (`size`, `theme=light\|dark`, `greyscale=true`, `format`, `fallback=lettermark\|404`). Free with a backlink to `https://gainflow.ai`; attribution-free from `$19/mo`                                                                                                    |
| List URLs on a domain                                 | `POST /v1/map`                                                                              | `1` credit; returns discovered sitemap & internal URLs                                                                                                                                                                                                                                                                    |
| Scrape 2-1,000 known URLs                             | `POST /v1/batches` -> `GET /v1/batches/{batch_id}?cursor=`                                  | Async queue, `1` credit per answered URL (`2` with Stealth), cursor-paginated items, instant `/cancel`                                                                                                                                                                                                                    |
| Crawl a website recursively                           | `POST /v1/crawl` -> `GET /v1/crawls/{crawl_id}?cursor=`                                     | Async with `max_pages`, `max_depth`, `include_paths`, `exclude_paths`, `allow_subdomains`, `ignore_query_parameters`, cursor-paginated pages                                                                                                                                                                              |
| Watch a page for changes                              | `POST /v1/monitors`, `GET/PATCH/DELETE /{id}`, `POST /{id}/run`, `GET /{id}/events`         | `interval_sec` 300-604800, `diff_mode: "text" \| "json" \| "semantic"`, `render_js`, `name`, `prompt`, on-demand `/run`                                                                                                                                                                                                   |
| Receive push notifications                            | `POST /v1/webhooks` -> `GET /v1/webhooks/{webhook_id}/deliveries`                           | Signed `X-Gainflow-Signature: t=<ts>,v1=<hex>` (HMAC-SHA256), 7 retries over 24 h                                                                                                                                                                                                                                         |
| Local businesses search & enrich                      | `POST /v1/businesses/search`, `GET /v1/businesses/{id}`, `POST /v1/businesses/{id}/enrich`  | `1` credit search (PostGIS radius, `status`, `min_reviews`, `sort_by`, `postal_code`), `+2` credits live website contact enrichment (`emails`, `sources`)                                                                                                                                                                 |
| Balance, usage, results, billing                      | `GET /v1/account/balance`, `/usage`, `/results/{id}`, `/billing/summary`, `/billing/prices` | `0` credits                                                                                                                                                                                                                                                                                                               |

### Best Practices for Agents

1. **Take advantage of the built-in demand cache** - `/v1/scrape` caches for **24 h (`max_age_sec: 86400`)**, `/v1/search` caches for **15 min (`max_age_sec: 900`)**, and `/v1/brands/*` caches for **30 days (`max_age_sec: 2592000`)**. Cache hits return in <25 ms (`1` credit for scrape/brands, `2` credits for search, and never pay the Stealth surcharge). Pass `max_age_sec: 0` (or `refresh: true` on brands) whenever you explicitly need a fresh live fetch. To re-read your own previous response for `0` credits, use `GET /v1/results/{result_id}`.
2. **Narrow `/v1/search` with `category`** - `research` keeps results to papers (arXiv, Nature, PubMed, Semantic Scholar, IEEE, ACM, ScienceDirect, bioRxiv), `developer` to code and docs (GitHub, Stack Overflow, MDN, npm, PyPI, docs.rs, pkg.go.dev), `news` defaults `freshness` to `month`, and `pdf` adds `filetype:pdf` to the query. Your own `include_domains` or `freshness` override the preset, and the search still costs `2` credits.
3. **Pass `zdr: true`** for sensitive URLs or queries so Gainflow skips all caching and retention.
4. **Prefer CSS `parse`, `include_selectors`, and `exclude_selectors` over LLM `extract`** when page structure is known - CSS operations cost `0` extra credits and run deterministically in milliseconds.
5. **Use `render_js: true` only for JS-heavy SPAs, `wait_for_selector`, `actions`, or `screenshot` (`screenshot_full_page`)** - plain `POST /v1/scrape` already auto-escalates when an empty SPA shell or anti-bot challenge is detected.
6. **Choose `country: "PL"` or `"US"`** when geo-localized content matters.
7. **Use `/v1/batches` or `/v1/crawl` for >5 pages** instead of sequential `/v1/scrape` loops, and paginate large results with `next_cursor`.
8. **Handle `RFC 9457` errors (`application/problem+json`)**: check `code` (`UNAUTHORIZED`, `FORBIDDEN`, `INSUFFICIENT_CREDITS`, `RATE_LIMITED`, `VALIDATION_ERROR`, `CONFLICT`, `UPSTREAM_FAILED`) and honor `Retry-After` on `429`/`503`.

## 5. Verifying Webhook Signatures

Every delivery sends `X-Gainflow-Signature: t=<unix_sec>,v1=<hmac_sha256_hex>` computed as `HMAC-SHA256(secret, "${t}.${rawBody}")`. Reject timestamps older than 5 minutes and compare signatures in constant time.
