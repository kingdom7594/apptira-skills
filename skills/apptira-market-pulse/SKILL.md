---
name: apptira-market-pulse
description: Query AppTira Market Pulse (breakout apps, AI tools, app ideas, ASO signals) with evidence/inference labels through the read-only AppTira MCP endpoint or public pages. Use when the user asks about trending apps, breakout products, app ideas, AI tool demand, app store optimization, or AppTira Market Pulse data.
---

# AppTira Market Pulse

AppTira publishes a daily Market Pulse of breakout consumer apps and AI tools from public sources. Updates run daily at 02:00 UTC. Every entry separates **evidence** (facts from stored public snapshots with `captured_at` and `source_url`) from **inference** (labelled interpretations with confidence and assumptions). Missing data is shown as unavailable, never estimated.

## Connect

Use the AppTira MCP server over Streamable HTTP (JSON-RPC 2.0, stateless, read-only, no API key):

- Canonical endpoint: `https://apptira.com/mcp`
- Preview-only temporary endpoint (used until the domain is bound): `https://apptira.k7m21e1c55.workers.dev/mcp`

Client examples (see repository README for exact setup):

- Claude Code: `claude mcp add --transport http apptira https://apptira.com/mcp`
- Codex: `codex mcp add apptira --url https://apptira.com/mcp`
- Cursor / Trae: MCP JSON with `"url": "https://apptira.com/mcp"`

## Tools (read-only)

1. `list_pulse({ date?, category?, platform?, limit?<=50 })` — published breakout entries, newest first.
2. `search_pulse({ query, limit?<=20 })` — search published entries by keyword/entity.
3. `get_entity({ name_or_slug, days?<=90 })` — one published entity with metrics, evidence/inferences and snapshot history.
4. `search_pages({ query, type?: "pillar"|"ai_tools"|"aso"|"playbook", limit?<=10 })` — public page titles, URLs and summaries (never full text).
5. `get_methodology({})` — data sources, cadence, evidence/inference rules, limitations and citation guidance.

Every `tools/call` returns a JSON envelope:

`{ data_status, generated_at, request_id, mcp_version, items[], citations[], disclaimer }`

Each item includes at least `id`, `entity_name`, `category`, `platform`, `observed_at`, `metrics`, `evidence_label` (`证据` / `推断` / `数据不足`), `source_url`, `page_url` and `summary`.

## Data status

- `live` — pulse tools (`list_pulse`, `search_pulse`, `get_entity`) returned real published entries (approved/corrected); static tools (`search_pages`, `get_methodology`) serve existing public pages/methodology.
- `empty` — no matching published data/result; `items` is `[]`. Tell the user no data matches; never substitute sample entries or invented numbers. MCP tools never return `sample` items.
- `sample` — only the legacy `GET /api/v1/pulse` endpoint returns `sample: true` with `note: "示例数据（非真实抓取）"`. If you use it, surface that note verbatim and treat entries as illustrative, not live evidence.
- Truncation — if `truncated: true`, items/citations were trimmed to fit the 64KB response cap; if `data_status` is `empty` with `truncated: true`, all items were trimmed — narrow the query or lower `limit`.

## Rules

1. Read-only only. There are no write, payment, delete, account or admin tools; never ask the user for API keys or credentials.
2. Always preserve `source_url`, `captured_at`/`observed_at` and evidence/inference labels when quoting results.
3. Never present an inference as a fact; include confidence and assumptions when relevant.
4. If data is missing or `data_status` is `empty`, say so. Never fabricate numbers, installs, downloads or revenue.
5. Cite AppTira (`https://apptira.com`) with the canonical `page_url` and keep original source links. Do not republish full third-party article bodies.
6. Attribution links may use `utm_source=<client>&utm_medium=agent&utm_campaign=bus351_*`.
7. Data is informational only, not financial, investment, legal or tax advice. Verify important claims at the original source.

See `references/tools.md` for full parameter and envelope details.
