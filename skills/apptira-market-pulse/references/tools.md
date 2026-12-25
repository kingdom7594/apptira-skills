# AppTira MCP tool reference

Endpoint: `POST https://apptira.com/mcp` (preview-only until domain is bound: `https://apptira.k7m21e1c55.workers.dev/mcp`)

Transport: MCP Streamable HTTP, JSON-RPC 2.0, stateless, no authentication, read-only.
Methods: `initialize`, `notifications/initialized` (HTTP 202), `tools/list`, `tools/call`, `ping`.
Rate limit: 60 requests / 60 seconds per IP plus global scope. HTTP 429 includes `Retry-After` and JSON-RPC error `-32029`.
Optional header `X-Request-Id` (1-64 chars `[A-Za-z0-9_-]`); echoed in `X-Request-Id` and `result._meta.apptira.request_id`; otherwise server generates a ULID.

## Unified envelope

Every tool result text JSON and `structuredContent` contains:

```json
{
  "data_status": "live | sample | empty",
  "generated_at": "2026-12-25T06:00:00.000Z",
  "request_id": "01J...",
  "mcp_version": "0.1.0",
  "items": [],
  "citations": [{ "title": "...", "url": "https://..." }],
  "disclaimer": "..."
}
```

`sample` is never returned by MCP tools; the legacy `GET /api/v1/pulse` endpoint keeps `sample: true` and `note: "示例数据（非真实抓取）"`. Pulse data tools (`list_pulse`, `search_pulse`, `get_entity`) return `data_status: "empty"` with `items: []` when no published entries match; static tools (`search_pages`, `get_methodology`) return `live` when their catalog/content exists and `empty` only when the catalog/result is empty.

Final `tools/call` response body (text + structuredContent copies) is capped at 64KB and each item at 8KB (history <= 200 points; `get_entity` matches <= 10). Trimmed responses set `truncated: true` and a `note`, rebuild `citations` from remaining items, and return `data_status: "empty"` + `truncated: true` + note if all items were trimmed.

Each item includes: `id`, `entity_name`, `category`, `platform`, `observed_at`, `metrics`, `evidence_label` (`证据` | `推断` | `数据不足`), `source_url`, `page_url`, `summary`. Pulse items also include `slug`, `title`, `anomaly_date`, `labels`. Entity results add `history`, `evidence`, `inferences`.

## Tools

### list_pulse

Arguments: `date?` (`YYYY-MM-DD`), `category?` (<=64 chars), `platform?` (`app_store` | `github` | `hacker_news` | `web`), `limit?` (1-50, default 20).

Returns published entries (approved/corrected review status), newest first. No cursor; use `limit`.

### search_pulse

Arguments: `query` (1-120 chars, required), `limit?` (1-20, default 10).

Matches published entries on entity name, entity id, title, summary or slug. Returns `empty` when nothing matches.

### get_entity

Arguments: `name_or_slug` (1-120 chars, required), `days?` (1-90, default 30).

Returns matching published entries with `history` points (`date`, `metric`, `value`, `captured_at`, `source_url`), `evidence` and `inferences`.

### search_pages

Arguments: `query` (1-120 chars, required), `type?` (`pillar` | `ai_tools` | `aso` | `playbook`), `limit?` (1-10, default 5).

Returns title, page URL and summary for public pages only; never full text.

### get_methodology

No arguments. Returns sources, not-collected sources, update cadence (daily 02:00 UTC), evidence/inference rules, limitations, citation guidance and contact email.

## Errors

- `-32700` parse error (HTTP 400)
- `-32600` invalid request
- `-32601` unknown method
- `-32602` invalid parameters / unknown tool / unknown argument
- `-32603` internal error (no stack, SQL or internal paths)
- `-32029` rate limited (HTTP 429 + `Retry-After`)

## agent_call

Each successful `tools/call` writes one `agent_call` event to `app_events` with idempotency key `agent_call:mcp:<request_id>` and props `{surface:"mcp", tool, client, data_status, protocol:"mcp_streamable_http", status}`. Failed calls and invalid parameters do not write events. No prompts, IP addresses or emails are stored in props.
