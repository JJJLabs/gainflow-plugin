---
name: gainflow
description: "Use Gainflow when the user needs live web data: a page, PDF or YouTube video transcript (with timestamps and language choice) as Markdown or JSON (JavaScript apps included), current prices, stock and listings read from store and marketplace pages, web search, site maps and crawls, brand logos, colors, fonts and DESIGN.md, merchant classification from a domain (KYB, MCC and NAICS 2022), or watching a page for changes. Also use when the user integrates the Gainflow API, SDKs or MCP server (https://api.gainflow.ai, https://mcp.gainflow.ai/mcp)."
license: MIT
metadata:
  author: gainflow
  version: "2.9"
  last_verified: "2027-01-01"
---

# Gainflow

Gainflow reads public web pages, PDFs and YouTube videos (with spoken transcripts and timestamps) as they are right now and returns clean Markdown or JSON, looks up a company's brand kit and KYB codes from its domain, searches the web, maps and crawls sites, and watches pages for changes. One account works over REST, the CLI (`gainflow-cli`), the TypeScript, Python and Go SDKs, webhooks and a hosted MCP server.

- **CLI (works keyless for quick tests):** `npx -y gainflow-cli@latest scrape https://gainflow.ai/pricing --keyless` or `npm i -g gainflow-cli` (`gainflow login`, `gainflow scrape`, `gainflow search`, `gainflow map`, `gainflow crawl`, `gainflow batch`, `gainflow brand`, `gainflow monitor`; docs: `https://docs.gainflow.ai/sdks/cli`)
- **REST API:** `https://api.gainflow.ai` (Bearer API key `gf_live_...`)
- **MCP server:** `https://mcp.gainflow.ai/mcp` (Streamable HTTP, OAuth sign-in or the same Bearer key; `ai.gainflow/mcp` in the official MCP Registry)
- **Contract:** `https://api.gainflow.ai/openapi.json` is the authority for paths, parameters and response fields. When this skill and the OpenAPI disagree, trust the OpenAPI.
- **Docs:** `https://docs.gainflow.ai` (index for agents: `https://docs.gainflow.ai/llms.txt`)
- **Live prices, no key:** `GET https://api.gainflow.ai/v1/billing/prices`

## First result after connecting

When asked how to start, offer one task on a public URL the user chooses. Clients with MCP prompts can open these by name. Other clients can use the tools directly. Do not run a demo on connection.

- `get_logo` uses `lookup_brand` to find available logo files and their source. Label fallbacks.
- `brand_kit` uses `lookup_brand` with `include: ["styleguide"]` for logo links, hex colors by role and fonts.
- `design_system` uses `lookup_brand` with `format: "design_md"` to show the design system as a fenced DESIGN.md reference without changing files.
- `kyb_review` uses `lookup_brand` with `include: ["kyb"]` for a preliminary business review. Show identity, domain age, policies, risk flags and missing evidence. Leave decisions to a human.
- `compare_plans` uses `scrape_url` to show a pricing table with a source link and unknowns marked.
- `preview_price_alert` uses `create_monitor` with `dry_run: true` to show current values and estimated credits. Wait for approval before saving.
- `classify_merchant` uses `lookup_brand` with `include: ["kyb"]` for suggested MCC and NAICS 2022 codes and a supporting quote. These estimates come from the website.

## Get access

Pick the first row that matches:

| Situation                                                    | Do this                                                                                                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Gainflow MCP tools (`scrape_url` ...) are in your tools      | Use them. The server signs the user in with OAuth in the browser; no key is needed.                                                        |
| `gainflow` CLI is installed (`gainflow --status`)            | Use `gainflow` with `--agent` / `--json` / `--select` for compact output, or `gainflow login`.                                             |
| `GAINFLOW_API_KEY` is set (or saved in `~/.gainflow.env`)    | Send `Authorization: Bearer $GAINFLOW_API_KEY`. Check it with the free `GET /v1/account/balance`.                                          |
| No key, and the task needs the API or code that will ship    | Ask the user for access (send them a link and code; they approve in their browser and you receive the key): `https://gainflow.ai/auth.md`. |
| The user wants Gainflow in Claude, ChatGPT or a coding agent | Connect the MCP server: `https://docs.gainflow.ai/connect-ai-apps`.                                                                        |

**Ask the user for access (first choice when you have no key):** Request access from Gainflow, show the user the returned link and code, and wait while they sign in or sign up and approve in their browser. You receive a `gf_live_...` key once (1,000 free credits a month, no card) and save it securely as `GAINFLOW_API_KEY`. Follow `https://gainflow.ai/auth.md` for the exact commands, user message and status handling. Never ask for a key in chat and never approve the request for the user.

**Or create a key manually at `https://app.gainflow.ai/api-keys`** (second option if the user prefers to do it themselves, or when asking for access is unavailable):

1. With explicit permission to create an account and key, an authorized inbox and secure storage, enter the email, choose **Continue with email** and, if the page offers a passkey, **Email sign-in code**. Enter the six-digit code only on that page. Otherwise, or for human verification, pause for the user.
2. Check the active account. Console keys have all API scopes. If that exceeds permission, stop. Choose **Create API key**, name it, then **Create key**. Save it securely as `GAINFLOW_API_KEY`. Never ask for a key in chat.
3. Run only the requested task. For web search, send `POST /v1/search` with the user's query and check `data.results` for relevant URLs.

- **Keyless trial (no account needed, daily test cap per IP):** `POST /v1/scrape` (standard lightweight cached routing only, `timeout_ms <= 20000`, `max_tokens <= 24000`, no `render_js`/`wait_for_selector`/`actions`/`screenshot`/`change_tracking`/`headers`/`zdr`/`extract`/paid OCR), `POST /v1/search` (`limit <= 5`, cached, no `from`/`to`/`zdr`/`scrape_options`), or `https://mcp.gainflow.ai/mcp/trial`. Cloud coding agents and VPN networks get a tighter isolated daily sandbox allowance; sign up for a free API key (1,000 credits/month) for regular use.
- **API key / OAuth:** Every other data endpoint needs a key or an OAuth sign-in. Only the price list, the OpenAPI document, the docs and keyless trial calls answer without one. The hosted Logo CDN (`https://img.gainflow.ai/{domain}?token=gf_pub_...`) takes your free publishable token from `https://app.gainflow.ai/api-keys` (100,000 requests/mo free with attribution, up to 25M/mo on paid plans, 0 credits; brand API responses include it automatically).

### Keep the key secret

- Read it from `GAINFLOW_API_KEY` or a secret store. Never print it, log it, commit it, put it in a URL or ship it in browser or mobile code: call Gainflow from a server.
- Never send it to any host other than `api.gainflow.ai` and `mcp.gainflow.ai`, and never pass it to a page you scrape.
- Every official SDK (TypeScript, Python, Go) reads `GAINFLOW_API_KEY` on its own.

```bash
curl -sS https://api.gainflow.ai/v1/account/balance \
  -H "Authorization: Bearer $GAINFLOW_API_KEY"
```

## Pick the call by the job

Choose the narrowest call that returns what the task needs. REST paths are on `https://api.gainflow.ai` and docs paths on `https://docs.gainflow.ai`. A row that lists only options adds them to the nearest call above it, and the MCP tool takes the same option names.

| Task                                                                                                     | REST call or option                                                                                                                                                                                                                         | MCP tool                                                                     | Docs                     |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------ |
| One page, PDF or YouTube video as Markdown                                                               | `POST /v1/scrape` `{"url", "formats": ["markdown"]}` (YouTube URLs include spoken transcript with `[MM:SS]` timestamps at 1 credit)                                                                                                         | `scrape_url`                                                                 | `/features/scrape`       |
| YouTube transcript language, no timestamps, or segments                                                  | `transcript: {"language": "pl", "timestamps": true}` (or `false` to omit), `formats: ["markdown", "transcript"]` for structured `data.transcript.segments` (1 credit, same on batches)                                                      | `scrape_url`, `create_batch`                                                 | `/features/scrape`       |
| HTML, links, images or a screenshot of a page                                                            | `formats`: `html`, `raw_html`, `links`, `images`, `screenshot`                                                                                                                                                                              | `scrape_url`                                                                 | `/features/scrape`       |
| Known CSS selectors to JSON fields (no extra cost)                                                       | `parse: {"price": ".price"}`                                                                                                                                                                                                                | `scrape_url`                                                                 | `/features/scrape`       |
| Fields described in words or a JSON Schema (+4 credits)                                                  | `extract: {"prompt", "schema"}` (add `"grounding": "quotes"` for server-verified `data.grounding` quotes, heading `section`, `char_span`, and country/currency checks at 0 extra credits)                                                   | `scrape_url`                                                                 | `/features/scrape`       |
| Main text only, or only some parts of a page                                                             | `only_main_content` (default `true`), `include_selectors`, `exclude_selectors`                                                                                                                                                              | `scrape_url`                                                                 | `/features/scrape`       |
| A long page within a token budget                                                                        | `max_tokens` (100 to 200,000); the answer says `meta.truncated`                                                                                                                                                                             | `scrape_url`                                                                 | `/features/scrape`       |
| A page that needs clicks, scrolling, typing or a wait                                                    | `render_js: true`, `wait_for_selector`, `wait_for_ms`, `actions` (up to 10), `timeout_ms` (up to `120000`)                                                                                                                                  | `scrape_url`                                                                 | `/features/scrape`       |
| Keep scraped page if post-fetch extract or OCR fails                                                     | `return_partial: true` (returns `200` with `meta.partial: true` at base page cost when extract/OCR fails)                                                                                                                                   | `scrape_url`                                                                 | `/features/scrape`       |
| A full-page screenshot                                                                                   | `formats: ["screenshot"]`, `screenshot_full_page: true`                                                                                                                                                                                     | `scrape_url`                                                                 | `/features/scrape`       |
| A scanned PDF or PDF with charts and complex tables                                                      | `ocr: "auto"` (+1/scanned page, up to 20), `"enhanced"` (+3/vision page for charts/tables, 0 for text pages, up to 25), `"force"` (+1/page, up to 50), or `"off"` (text only) on scrape, batch, crawl, monitor, and search `scrape_options` | `scrape_url`, `create_batch`, `create_crawl`, `create_monitor`, `search_web` | `/features/scrape`       |
| A page from a specific country (direct exits: US, PL, GB, DE, SG, BR, IN)                                | `country: "DE"` (ISO 3166-1 alpha-2; other codes fall back to the nearest direct exit, reported in `meta.country`, `meta.country_mismatch`, `meta.country_request_url`, and a Markdown notice)                                              | `scrape_url`                                                                 | `/features/scrape`       |
| A fresh read instead of the cached copy                                                                  | `max_age_sec: 0`                                                                                                                                                                                                                            | `scrape_url`                                                                 | `/freshness-and-zdr`     |
| What URLs will cost, before reading them (free)                                                          | `GET /v1/scrape/estimate?url=`, `POST /v1/scrape/estimate` (1,000 URLs)                                                                                                                                                                     | -                                                                            | `/credits`               |
| Your own earlier answer again (free, 30 days)                                                            | `GET /v1/results/{result_id}` with the call's `meta.request_id`                                                                                                                                                                             | -                                                                            | `/freshness-and-zdr`     |
| Find pages about a topic                                                                                 | `POST /v1/search` `{"query", "limit"}` (up to 100; best-effort `from`/`to` YYYY-MM-DD dates)                                                                                                                                                | `search_web`                                                                 | `/features/search`       |
| Search within sites, a time window or a kind of source                                                   | `include_domains`, `exclude_domains`, `freshness`, `category`                                                                                                                                                                               | `search_web`                                                                 | `/features/search`       |
| Search and read the top results in one call                                                              | `scrape_options` (+1 credit per result read, up to 5)                                                                                                                                                                                       | `search_web`                                                                 | `/features/search`       |
| Every URL on a site, optionally matching a word                                                          | `POST /v1/map` `{"url", "search", "limit"}` (up to 5,000)                                                                                                                                                                                   | `map_site`                                                                   | `/features/map`          |
| A list of known URLs (up to 10,000; 1,000 on Free)                                                       | `POST /v1/batches`, then `GET /v1/batches/{batch_id}?cursor=`, `GET .../export` (NDJSON <= 100 items; `400` > 100), or `GET .../export?mode=async` / `POST .../exports` (signed GCS `.ndjson.gz`)                                           | `create_batch`, `get_batch`, `export_batch`                                  | `/features/batches`      |
| A whole site or section, following links                                                                 | `POST /v1/crawl` (`max_pages` up to 500), then `GET /v1/crawls/{crawl_id}`                                                                                                                                                                  | `create_crawl`, `get_crawl`                                                  | `/features/crawl`        |
| Stop a batch or a crawl                                                                                  | `POST /v1/batches/{batch_id}/cancel`, `POST /v1/crawls/{crawl_id}/cancel`                                                                                                                                                                   | `cancel_batch`, `cancel_crawl`                                               | `/features/batches`      |
| Logos, colors, fonts, AI context, homepage screenshot and socials of a company                           | `GET /v1/brands/{domain}` (add `?include=styleguide,context,screenshot` or `?format=context_md`)                                                                                                                                            | `lookup_brand`                                                               | `/features/brands`       |
| A brand from a work email or a page URL                                                                  | `POST /v1/brands/lookup` `{"email"}` or `{"url"}`                                                                                                                                                                                           | `lookup_brand`                                                               | `/features/brands`       |
| A site's design system as `DESIGN.md`                                                                    | `GET /v1/brands/{domain}?format=design_md`, `npx gainflow-design {domain}`                                                                                                                                                                  | `lookup_brand` with `format`                                                 | `/sdks/design-cli`       |
| KYB: MCC with risk tier, NAICS 2022, SIC, PKD, legal entity                                              | `GET /v1/brands/{domain}?include=styleguide,kyb`                                                                                                                                                                                            | `lookup_brand`                                                               | `/features/brands`       |
| Brand kits and KYB for up to 100 domains (bad or timed-out items fail per item at 0 credits; retry 504s) | `POST /v1/brands/batch` `{"domains": [...]}`                                                                                                                                                                                                | `lookup_brands_batch`                                                        | `/features/brands`       |
| Prewarm brand cache ahead of time (0 credits) or read cache-only (`404` at 0 credits on miss)            | `POST /v1/brands/prewarm` `{"domains": [...]}`, then `GET /v1/brands/{domain}?cache_only=true`                                                                                                                                              | `prewarm_brands`, `lookup_brand`                                             | `/features/brands`       |
| Webhook notifications when a brand changes logo, primary color, name or company facts (5 credits/month)  | `POST /v1/brands/subscriptions` `{"domain", "webhook_id"}`, `GET /v1/brands/subscriptions`, `DELETE /v1/brands/subscriptions/{subscription_id}` (`brand.changed` event, 2-check anti-flicker confirmation)                                  | -                                                                            | `/features/brands`       |
| Multi-page store brand & layout profile (1 to 15 pages)                                                  | `POST /v1/brands/profiles` `{"store_url", "pages"}`, then `GET /v1/brands/profiles/{profile_id}` (or `?format=design_md`)                                                                                                                   | `create_brand_profile`, `get_brand_profile`                                  | `/features/brands`       |
| Public ad transparency libraries (Google & Meta)                                                         | `POST /v1/ads/search` `{"query"}`, `POST /v1/ads/company` `{"domain", "include"}`, `GET /v1/ads/company/{domain}`                                                                                                                           | `search_ads`, `company_ads`                                                  | `/mcp-tools`             |
| A logo image in HTML, an email or a spreadsheet                                                          | `https://img.gainflow.ai/{domain}?size=128&token=gf_pub_...` (0 credits; token in console)                                                                                                                                                  | -                                                                            | `/features/brands`       |
| Watch a page and hear when a value changes                                                               | `POST /v1/monitors` (`url`, optional `prompt`, or explicit `parts`, `extract_schema`, `when`, `threshold`, `interval_sec`, `prefer_monthly_billing`, `alert_cadence`; returns `observed`, `compiled_rule`, `rule_evaluation`)               | `create_monitor`                                                             | `/features/monitors`     |
| Create up to 20 monitors in one call                                                                     | `POST /v1/monitors/batch` `{"monitors": [...], "skip_existing": true}`                                                                                                                                                                      | -                                                                            | `/features/monitors`     |
| Watch a company job board or `/careers` page                                                             | `POST /v1/monitors` with `recipe_id: "jobs"`, `diff_mode: "text"`, no `parts`/`extract_schema` (deterministic role diffs + formatted alerts; 0 extra AI credits without `prompt`)                                                           | `create_monitor`, `resolve_monitor_recipe`                                   | `/features/monitors`     |
| Preview what a monitor will watch before saving                                                          | `POST /v1/monitors` with `dry_run: true` (10-min cache reused on create for 0 extra credits)                                                                                                                                                | `create_monitor` (`dry_run: true`)                                           | `/features/monitors`     |
| A ready monitor setup (prices, changelog, legal pages ...)                                               | `GET /v1/monitor-recipes`, `POST /v1/monitor-recipes/{id}/resolve`                                                                                                                                                                          | `list_monitor_recipes`, `resolve_monitor_recipe`                             | `/features/monitors`     |
| Check a monitor now or read its history                                                                  | `POST /v1/monitors/{monitor_id}/run`, `GET .../events`                                                                                                                                                                                      | `run_monitor`, `list_monitor_events`                                         | `/features/monitors`     |
| Pause, change or delete a monitor                                                                        | `PATCH /v1/monitors/{monitor_id}`, `DELETE ...`                                                                                                                                                                                             | `update_monitor`, `delete_monitor`                                           | `/features/monitors`     |
| Changes and finished jobs pushed to your server                                                          | `POST /v1/webhooks` (`monitor.changed`, `batch.completed`, `crawl.completed`, `brand.changed`)                                                                                                                                              | -                                                                            | `/features/webhooks`     |
| Alerts by email, Slack or Telegram                                                                       | `GET /v1/destinations`, `POST /v1/telegram-links`, then `destination_ids`                                                                                                                                                                   | `list_destinations`, `destination_ids`                                       | `/features/destinations` |
| Credits left, plan and ZDR access                                                                        | `GET /v1/account/balance`                                                                                                                                                                                                                   | `get_account_balance`                                                        | `/account-and-billing`   |
| What used the credits                                                                                    | `GET /v1/account/usage`                                                                                                                                                                                                                     | `get_account_usage`                                                          | `/credits`               |
| Plans and credit packs                                                                                   | `GET /v1/billing/prices` (no key)                                                                                                                                                                                                           | -                                                                            | `/credits`               |

### Routing rules

- **Facts that live on a page or YouTube video** (prices, stock, listings, auctions, reviews, tables, YouTube spoken transcripts, contact details) come from `scrape_url` or `POST /v1/scrape`. On YouTube URLs (`watch`, `youtu.be`, Shorts, finished livestreams), `scrape_url` returns the full spoken transcript with timestamps in the video's original language by default (preferring manual captions over auto-generated) at 1 credit; pass `transcript: {"language": "pl"}` to pick a caption language or `formats: ["markdown", "transcript"]` for structured segments. Search snippets come from an index and can be days or months old: never answer price, stock, availability or "right now" questions from snippets alone.
- **Store, marketplace or catalog questions** ("cheapest ...", "auctions ending today", "homes under $400k"): read the site's own search results page (its search URL with the user's query) instead of searching the web, then open single offers when you need their details.
- **Check `meta.country` when country or local currency matters.** Direct exits run in `US`, `PL`, `GB`, `DE`, and `SG`; other `country` codes fall back to the nearest direct exit region (`meta.country_mismatch: true`, `meta.warnings`, and a leading Markdown notice). Never present a price read from a fallback exit country as local to the requested country.
- **Ground high-stakes extractions with `extract.grounding: "quotes"` (0 extra credits beyond extract).** When extracting prices, plan tables or figures where proving the exact source row and currency matters, pass `extract: { prompt, schema, grounding: "quotes" }` alongside `country` so `data.grounding` verifies each value verbatim (`status`: `verified`, `partial`, `unverified`, or `currency_mismatch`).
- **More than about 5 pages:** use a batch or a crawl, not a loop of single scrapes, and page through results with `next_cursor`.
- **A purpose-built call beats a general scrape:** use a brand lookup for logos, colors and KYB, and a monitor for change tracking.
- **Monitors by name:** the MCP tools that manage a monitor take it as the user names it (`monitor: "python.org downloads"`) or by `monitor_id`. A delete named in words shows the monitor first and deletes only after the user confirms.
- **Destinations** (webhooks, email, Telegram, Slack) are set up in the console or over REST; over MCP, call `list_destinations` to see connected channels and their IDs, then pass them in `destination_ids`.

## Connect over MCP

```bash
# Claude Code, for every project
claude mcp add --scope user --transport http gainflow https://mcp.gainflow.ai/mcp
```

Then run `/mcp` to sign in. Where there is no browser (CI, servers), send the key instead: `--header "Authorization: Bearer $GAINFLOW_API_KEY"`. Claude and ChatGPT install Gainflow from their own directories; any other client that supports remote MCP over HTTP needs only the URL. Setup for each app: [Connect AI apps](https://docs.gainflow.ai/connect-ai-apps).

The server has 29 tools: `scrape_url`, `search_web`, `map_site`, `search_brands`, `lookup_brand`, `lookup_brands_batch`, `create_brand_profile`, `get_brand_profile`, `search_ads`, `company_ads`, `create_batch`, `get_batch`, `export_batch`, `cancel_batch`, `create_crawl`, `get_crawl`, `cancel_crawl`, `list_monitor_recipes`, `resolve_monitor_recipe`, `list_destinations`, `create_monitor`, `list_monitors`, `get_monitor`, `update_monitor`, `run_monitor`, `list_monitor_events`, `delete_monitor`, `get_account_balance` and `get_account_usage`. Details: [MCP tools](https://docs.gainflow.ai/mcp-tools). A tool error comes back as text that starts with a stable code, such as `INSUFFICIENT_CREDITS`.

## Create a monitor (worked alert example)

A good monitor `prompt` names both **what to watch** on the page and **when to alert** (for example: `"Alert when the Starter plan price changes"` or `"Alert when any plan price drops; ignore copy tweaks"`). In default auto-configure mode, Gainflow reads the live page once, picks the best watching strategy, saves the baseline, and returns live `observed` values immediately.

Working example you can run as-is (daily check, 30 credits/month; pass `dry_run: true` first to preview live `observed` values without saving, then call again within 10 minutes at 0 extra credits):

**Over MCP (ChatGPT, Claude, Cursor, Gemini CLI):**

```json
{
  "url": "https://gainflow.ai/pricing",
  "prompt": "Alert when the Starter plan price changes",
  "interval_sec": 86400,
  "dry_run": true
}
```

Show the returned `observed.values` (including each value's verbatim `evidence` quote and `section` so you can confirm the exact pricing card or table row), `example_alert`, and `estimated_credits_per_month` to the user. Once they confirm (and optionally give `destination_ids` from `https://app.gainflow.ai/destinations` for email, Slack, Telegram or webhooks), call `create_monitor` again without `dry_run` to save it at 0 extra credits. Future change events (`list_monitor_events` and `monitor.changed` webhooks) automatically include `evidence_before`, `evidence_after`, and `section` on watched `fields` and hold cross-currency flips (`currency_drift`) instead of firing false price alerts.

**Over REST (`curl`):**

```bash
# Preview first (nothing saved; cached 10 minutes for 0 extra credits on create)
curl -sS -X POST https://api.gainflow.ai/v1/monitors \
  -H "Authorization: Bearer $GAINFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://gainflow.ai/pricing",
    "prompt": "Alert when the Starter plan price changes",
    "interval_sec": 86400,
    "dry_run": true
  }'

# Create in 1 call (returns the saved monitor with live observed values)
curl -sS -X POST https://api.gainflow.ai/v1/monitors \
  -H "Authorization: Bearer $GAINFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://gainflow.ai/pricing",
    "prompt": "Alert when the Starter plan price changes",
    "interval_sec": 86400,
    "destination_ids": ["DESTINATION_ID"]
  }'
```

### Watch a job board or careers page

For hosted job boards and company `/careers` or `/jobs` index pages, **do not pass `parts` or `extract_schema`**. Keep plain-page mode (`diff_mode: "text"`) with `recipe_id: "jobs"`. Gainflow automatically runs a deterministic role-diff engine (embedded board JSON / JSON-LD first, linear Markdown fallback) that ignores ATS filter-bar and counter churn, tracks **New**, **Updated** (title or location), and **Removed** roles, and formats them into Slack, Telegram, email (`alert_message: { "style": "before_after", "fields": null }` by default), and webhook payloads (`fields.open_roles`, `fields.open_role_count`, `diff_summary.entity_change`).

- **From a company domain:** call `resolve_monitor_recipe` (`POST /v1/monitor-recipes/jobs/resolve`) with `recipe_id: "jobs"` and `input: "<company-domain>"` first to discover the board URL and whether client-side rendering (`render_js: true`) is needed, then pass its `monitor_config` to `create_monitor`.
- **From a known board or `/careers` URL:** call `create_monitor` with `recipe_id: "jobs"` and `dry_run: true` to preview detected roles and `render_js`, then save with the user's `destination_ids` (from `list_destinations`).
- **Credits & optional `prompt`:** omit `prompt` to get every opened, updated, and removed role at **0 extra AI credits** (1 check credit only). Pass a `prompt` (for example `"Alert only when a new engineering role in Europe opens. Name the role and location."`) only when you want AI filtering (+1 AI credit, billed only on checks where roles changed).
- **Upgrading an existing job monitor:** call `update_monitor` (`PATCH /v1/monitors/{monitor_id}`) with `recipe_id: "jobs"`, `alert_message: { "style": "before_after", "fields": null }`, and `parts: null` if it previously watched pinned parts (over REST, also pass `extract_schema: null` if it previously used a schema).

**Over MCP:**

```json
{
  "url": "https://<company-domain>/careers",
  "recipe_id": "jobs",
  "interval_sec": 86400,
  "alert_message": { "style": "before_after", "fields": null },
  "destination_ids": ["DESTINATION_ID"]
}
```

**Over REST (`curl`):**

```bash
curl -sS -X POST https://api.gainflow.ai/v1/monitors \
  -H "Authorization: Bearer $GAINFLOW_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://<company-domain>/careers",
    "name": "Company open roles",
    "recipe_id": "jobs",
    "diff_mode": "text",
    "interval_sec": 86400,
    "alert_message": { "style": "before_after", "fields": null },
    "destination_ids": ["DESTINATION_ID"]
  }'
```

## Use the SDKs

| Language   | Install                                     | Client                                      | Docs               |
| ---------- | ------------------------------------------- | ------------------------------------------- | ------------------ |
| TypeScript | `npm install gainflow-ai`                   | `import GainflowClient from "gainflow-ai"`  | `/sdks/typescript` |
| Python     | `pip install gainflow`                      | `GainflowClient()`, `AsyncGainflowClient()` | `/sdks/python`     |
| Go         | `go get github.com/gainflow-ai/gainflow-go` | `gainflow.NewClient()`                      | `/sdks/go`         |

Both read `GAINFLOW_API_KEY`, retry `408`, `429`, `502`, `503` and `504` twice with backoff, and raise `GainflowApiError` with `status`, `code` and the request ID (`requestId` in TypeScript, `request_id` in Python). They do not add an `Idempotency-Key` themselves: pass one on paid calls so a retry is never charged twice. Endpoints without a method go through the client's low-level `request` method, which keeps the auth and retries.

```ts
import GainflowClient from "gainflow-ai"

const gf = new GainflowClient()

const page = await gf.scrape(
  {
    url: "https://gainflow.ai/pricing",
    formats: ["markdown"],
    parse: { plans: "h3" },
  },
  { idempotencyKey: crypto.randomUUID() }
)
if (page.meta.outcome !== "ok") {
  // The site returned a blocked or error page; check meta.credits_used (0 for 403/blocked, 1 for 404/410).
}

const brand = await gf.brands.get("gainflow.ai", {
  include: ["styleguide", "kyb"],
})
const designMd = await gf.brands.designMd("gainflow.ai")
const monitor = await gf.monitors.create({
  url: "https://gainflow.ai/pricing",
  prompt: "Alert when the Starter plan price changes",
  interval_sec: 86400,
})
```

```python
import uuid
from gainflow import GainflowClient

with GainflowClient() as gf:
    page = gf.scrape(
        "https://gainflow.ai/pricing",
        formats=["markdown"],
        idempotency_key=str(uuid.uuid4()),
    )
    results = gf.search("web data API for AI agents", category="developer", limit=5)
    brand = gf.brands.get("gainflow.ai", include=["styleguide", "kyb"])
    batch = gf.batches.create(urls=["https://gainflow.ai", "https://gainflow.ai/pricing"])
    monitor = gf.monitors.create(
        url="https://gainflow.ai/pricing",
        prompt="Alert when the Starter plan price changes",
        interval_sec=86400,
    )
```

## Budget credits

Every paid answer reports `meta.credits_used` and `meta.credits_remaining` (also the `X-Credits-Remaining` header). Prices as of 2026-12-11; `https://docs.gainflow.ai/credits` and `GET /v1/billing/prices` are always current.

| Call                                                                          | Credits                                                                                                            |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Scrape a page, PDF or YouTube video (with transcript), live or from cache     | 1, 2 for more complex pages (picked automatically)                                                                 |
| `extract` on a scrape                                                         | +4                                                                                                                 |
| Long PDFs beyond 20 pages (text PDFs, up to 200 pages — all endpoints)        | +1 per 20 additional pages (pages already billed by OCR excluded)                                                  |
| PDF OCR (`auto` / `force`), when it runs (all endpoints; `ocr: "off"` skips)  | +1 a page                                                                                                          |
| PDF enhanced vision (`ocr: "enhanced"`)                                       | +3 per chart/table/scan page (remaining text pages follow 20-page tier)                                            |
| CSS `parse`, selectors, actions, screenshots                                  | 0 extra                                                                                                            |
| Search                                                                        | 2, +1 for each result read with `scrape_options` (+ standard PDF page/OCR credits on PDFs)                         |
| Map a site                                                                    | 1                                                                                                                  |
| Batch or crawl                                                                | 1 per page the site answers (0 for blocked, empty or no-answer), 2 for more complex pages (+ PDF page/OCR credits) |
| Brand lookup or `DESIGN.md` (domain, URL, work email, ticker, ISIN or crypto) | 5 credits, KYB audit included (0 when the page cannot be read or identifier is not found)                          |
| AI brand context (`include=context` or `format=context_md`)                   | +5 (10 total; waived if AI brand context cannot be generated)                                                      |
| Brand batch                                                                   | 5 credits, KYB audit included, per domain (+5 with `include=context`)                                              |
| Card transaction descriptor to brand (`POST /v1/brands/transaction`)          | 5 credits base when matched (+5 with `include=context`; 0 credits on `404 NOT_FOUND`)                              |
| Multi-page store brand profile                                                | 150 credits per page read successfully (0 credits for failed or 404 pages)                                         |
| Monitor check, the first one too                                              | 1, 2 for more complex pages (+ PDF page/OCR credits); +1 on a change when read by an AI rule                       |
| Monitor setup (`dry_run: true`) or initial check                              | 1, 2 for more complex pages; 0 extra on 10-minute cache reuse                                                      |
| Logo URL, estimates, balance, usage, stored results, webhooks                 | 0                                                                                                                  |

Blocked pages (HTTP 403 or block pages), sites that never answer, and 5xx errors cost 0 credits (the reserved hold is released); responded 404/410 pages cost 1 credit. Empty pages (`outcome: "empty"`) cost 1 credit on `/v1/scrape`, and 0 credits in batches, crawls and monitors. Plans: Free 1,000 credits a month (20 requests a minute); Starter $19 a month for 15,000 credits; Growth $89 for 120,000; Scale $299 for 500,000 with Zero Data Retention. One-time packs: 10,000 credits for $20, 50,000 for $99.

Worked examples:

- **Answer a research question:** one search with `scrape_options` reading 3 results is 2 + 3 = 5 credits.
- **Read 40 product pages:** one batch of 40 URLs is 40 credits, twice that at most if every page is a more complex one.
- **Enrich and underwrite 25 merchants:** one brand batch with `include: ["styleguide", "kyb"]` is 25 lookups, 125 credits.
- **Read a docs site:** a crawl with `max_pages: 200` costs at most 200 credits, twice that if every page is a more complex one. `max_pages` is a hard cap.
- **Watch a pricing page:** hourly for 30 days is 720 checks, about 720 credits; every 5 minutes is about 8,640. Pick the slowest interval that still serves the user.

Rules:

- Before a job that could cost more than about 100 credits or a tenth of the balance, check `GET /v1/account/balance`, tell the user the estimate and wait for a yes.
- Set hard caps (`limit`, `max_pages`, `max_depth`, the batch size) and price unknown URLs first with the free estimate.
- Use the caches: scrapes are cached 24 hours, searches 15 minutes, brands 90 days (24 hours with `kyb`). Pass `max_age_sec: 0` (`refresh: true` on brands) only when the user needs a fresh read, and reread your own answers free with `GET /v1/results/{result_id}`.
- Prefer CSS `parse` to `extract` when you know the page's structure.
- Avoid looping on a URL that keeps answering 403 or a block page: blocked pages cost 0 credits, but still count against your rate limit.

## Handle errors

Errors are RFC 9457 `application/problem+json` with a stable `code` and a `request_id`. Branch on `code`, not on `title` or `detail`.

| Status   | Code                   | What to do                                                                                                                                                                                                     |
| -------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400      | `VALIDATION_ERROR`     | Fix the request; `detail` names the field. Do not retry unchanged.                                                                                                                                             |
| 401      | `UNAUTHORIZED`         | The key is missing, wrong or revoked. Ask the user for access with a link and code (`https://gainflow.ai/auth.md`) or let them create a key manually; do not ask for a key in chat and do not retry unchanged. |
| 402      | `INSUFFICIENT_CREDITS` | Stop. Tell the user the balance ran out and link `https://app.gainflow.ai/billing`. Crawls, batches and monitors need 1 credit to start.                                                                       |
| 403      | `FORBIDDEN` and others | A plan limit or a feature on a higher plan (such as `zdr: true` below Scale). Read `detail`, tell the user, do not retry.                                                                                      |
| 404      | `NOT_FOUND`            | Check the ID in the path.                                                                                                                                                                                      |
| 409      | `CONFLICT`             | An `Idempotency-Key` was reused with a different body, or a stored result is still running. Use a new key for a new request.                                                                                   |
| 410      | `RESULT_*`             | The stored result expired, was never kept (`zdr`) or does not exist. Run the call again.                                                                                                                       |
| 429      | `RATE_LIMITED`         | Wait `RateLimit-Reset` seconds (also `retry_after_sec` in the body), then retry with the same `Idempotency-Key`.                                                                                               |
| 502      | `UPSTREAM_FAILED`      | The target site failed; nothing was charged. Retry later, a few times at most.                                                                                                                                 |
| 500, 503 | `INTERNAL_ERROR`       | Retry with exponential backoff, or after `Retry-After` seconds when it is set.                                                                                                                                 |

- **Retry safely.** Send `Idempotency-Key: <uuid>` (up to 128 characters, kept 24 hours) on `POST /v1/scrape`, `/v1/map`, `/v1/search`, `/v1/brands/lookup` and `/v1/brands/batch`. A retry with the same key and body returns the first answer and is charged once. Retry only network errors, timeouts (`408`, `504`), `429`, `500`, `502` and `503`.
- **A 200 can still be a failed page.** `POST /v1/scrape` answers 200 when the site answered at all; read `meta.outcome` (`ok`, `blocked`, `empty`) and `meta.status_code` before you trust the content.
- **Rate limits** are per account per minute (Free 20, Starter 300, Growth 1,000, Scale 3,000). Every answer carries `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`.
- **A plain-text 403 with `error code: 1010`** comes from the edge in front of the API, which refuses some default client signatures such as Python's `urllib`. Use an SDK, `curl`, `httpx` or `requests`, or send your own `User-Agent`.
- **Report the `request_id`** when you ask for help: hello@gainflow.ai.

## Verify webhook signatures

Every delivery sends `X-Gainflow-Signature: t=<unix_sec>,v1=<hmac_sha256_hex>`, computed as `HMAC-SHA256(secret, "${t}.${rawBody}")` over the raw request body. Reject timestamps older than 5 minutes and compare signatures in constant time. Gainflow tries a delivery up to 7 times over about 13 hours, so make the handler idempotent. Details: [Webhooks](https://docs.gainflow.ai/features/webhooks).

## Sensitive data

Pass `zdr: true` (Scale and Enterprise plans) on a scrape, search or brand lookup so Gainflow keeps no cache or stored copy. Check `capabilities.zdr` (`none`, `optional`, `always`) in `GET /v1/account/balance` first; lower plans answer `403`.

## Completion checklist

Before you finish a task that used Gainflow:

- [ ] The key came from the environment or a secret store and appears nowhere in code, logs, URLs or your reply.
- [ ] Every paid `POST` that can be retried carries an `Idempotency-Key`.
- [ ] Each page result was checked for `meta.outcome` and `meta.status_code`, not only the HTTP status.
- [ ] Prices, stock and other "right now" facts came from a page you read, not from search snippets, and you cited its URL.
- [ ] Large jobs had hard caps, and you told the user what they cost (`meta.credits_used`) when it was more than a few credits.
- [ ] Monitors, webhooks and batches you created only to test were deleted or canceled.
- [ ] Error handling branches on `code` and honors `RateLimit-Reset` and `Retry-After`.
- [ ] A webhook handler verifies `X-Gainflow-Signature` on the raw body.
