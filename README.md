# AppTira Market Pulse — Skill & MCP

AppTira Market Pulse gives AI coding agents (Claude Code, Cursor, Codex, Trae) daily breakout data for apps and AI tools with evidence/inference labels, through a read-only MCP endpoint and an installable skill.

- **Skill**: `apptira-market-pulse` (`skills/apptira-market-pulse/SKILL.md`)
- **MCP endpoint**: `https://apptira.com/mcp` — Streamable HTTP, JSON-RPC 2.0, stateless, no auth, read-only
- **Tools**: `list_pulse`, `search_pulse`, `get_entity`, `search_pages`, `get_methodology` (5 total; no write/admin/payment tools)
- **License**: MIT (code and skill instructions). Site data is not relicensed: quote facts/titles/metrics with source links only; do not bulk redistribute or republish third-party article bodies.
- **Repo contains no secrets, tokens, personal data or executable hooks.**

> Preview-period temporary MCP address: `https://apptira.k7m21e1c55.workers.dev/mcp` — use this only until `apptira.com` is bound; switch to `https://apptira.com/mcp` afterwards.

## 1. Install the skill

Requires Node.js and npm. `npx` downloads and runs a third-party CLI (`skills`, https://www.npmjs.com/package/skills); review it before installing. The CLI prompts you to choose the assistant and install scope (project or global).

```sh
npx skills add kingdom7594/apptira-skills --skill apptira-market-pulse
```

This installs `skills/apptira-market-pulse/SKILL.md` into the selected assistant's skills directory. Use `--agent claude-code` to skip the assistant prompt, `-g` for global scope, and `--copy` to copy instead of symlink.

## 2. Connect the MCP server

Canonical endpoint: `https://apptira.com/mcp` (preview-only until the domain is bound: `https://apptira.k7m21e1c55.workers.dev/mcp`).

Claude Code:

```sh
claude mcp add --transport http apptira https://apptira.com/mcp
```

Codex:

```sh
codex mcp add apptira --url https://apptira.com/mcp
```

Cursor — MCP settings JSON (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "apptira": {
      "url": "https://apptira.com/mcp"
    }
  }
}
```

Trae — MCP settings JSON (Remote/HTTP MCP server):

```json
{
  "mcpServers": {
    "apptira": {
      "url": "https://apptira.com/mcp"
    }
  }
}
```

Client availability note (verified 2026-12-26): `npx skills add` installation was tested in a clean directory with `skills` CLI 1.12.1; the skill was discovered as `apptira-market-pulse` and installed into `.agents/skills/apptira-market-pulse` (linked to `.claude/skills/apptira-market-pulse`). Rendering inside Claude Code / Cursor / Codex / Trae desktop clients was not available in the build environment, so client-UI visibility is marked `pending` rather than claimed. The wire protocol was verified with `curl` against the site Worker bundle.

## 3. Quick start (curl, 5 commands)

```sh
# 1) initialize
curl -sS -X POST https://apptira.com/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
# 2) initialized notification (HTTP 202, empty body)
curl -sS -o /dev/null -w '%{http_code}\n' -X POST https://apptira.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized","params":{}}'
# 3) list tools
curl -sS -X POST https://apptira.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
# 4) call list_pulse
curl -sS -X POST https://apptira.com/mcp -H 'Content-Type: application/json' -H 'X-Request-Id: quickstart-1' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_pulse","arguments":{"limit":5}}}'
# 5) call methodology
curl -sS -X POST https://apptira.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_methodology","arguments":{}}}'
```

For the preview address replace `https://apptira.com/mcp` with `https://apptira.k7m21e1c55.workers.dev/mcp` until the domain is bound.

## 4. Tools, parameters, envelope and limits

| Tool | Arguments | Max `limit` |
| --- | --- | --- |
| `list_pulse` | `date?` (`YYYY-MM-DD`), `category?` (<=64 chars), `platform?` (`app_store` / `github` / `hacker_news` / `web`), `limit?` | 50 (default 20) |
| `search_pulse` | `query` (1–120 chars, required), `limit?` | 20 (default 10) |
| `get_entity` | `name_or_slug` (1–120 chars, required), `days?` (1–90, default 30) | — |
| `search_pages` | `query` (1–120 chars, required), `type?` (`pillar` / `ai_tools` / `aso` / `playbook`), `limit?` | 10 (default 5) |
| `get_methodology` | none | — |

Every `tools/call` returns a JSON envelope as the text content and `structuredContent`:

```json
{
  "data_status": "live | empty",
  "generated_at": "2026-12-25T06:00:00.000Z",
  "request_id": "01J...",
  "mcp_version": "0.1.0",
  "items": [],
  "citations": [{ "title": "...", "url": "https://..." }],
  "disclaimer": "..."
}
```

Each item includes at least `id`, `entity_name`, `category`, `platform`, `observed_at`, `metrics`, `evidence_label` (`证据` / `推断` / `数据不足`), `source_url`, `page_url` and `summary`.

### `data_status` semantics

- Pulse data tools (`list_pulse`, `search_pulse`, `get_entity`) only return published entries (approved/corrected review status): `live` when matching published entries exist; otherwise `empty` with `items: []`. They never return `sample` entries.
- Static public tools (`search_pages`, `get_methodology`) serve existing public pages/methodology: `live` when their catalog/content exists; `empty` only when the catalog/result is empty (for example a `search_pages` query with no matching page).
- `sample` is never returned by MCP tools. It exists only on the legacy `GET /api/v1/pulse` endpoint (`sample: true`, `note: "示例数据（非真实抓取）"`); expose that note verbatim if you use that endpoint.
- **Response size and truncation**: each `tools/call` response body (including both text and structured content copies) is capped at 64KB; individual items are capped at 8KB (summary/evidence/inference lengths, history points <= 200, `get_entity` matches <= 10). When trailing items are trimmed, the envelope includes `truncated: true` and a `note`, and `citations` is rebuilt from the remaining items only. If all items are trimmed, the response returns `data_status: "empty"`, `truncated: true`, `items: []` and a `note` instead of `live` with an empty list. Narrow the query or reduce `limit` to retrieve complete items.

### Transport, rate limits and errors

- `POST /mcp`: MCP Streamable HTTP, JSON-RPC 2.0, stateless, no authentication, Cloudflare Workers compatible.
- `initialize`, `notifications/initialized` (HTTP 202), `tools/list`, `tools/call`, `ping`.
- Rate limit: 60 requests / 60 seconds per IP plus global scope. HTTP 429 with `Retry-After` and JSON-RPC error `-32029`.
- Responses are capped at 64 KB (`limit` caps above).
- Optional `X-Request-Id` (1–64 chars `[A-Za-z0-9_-]`); echoed in the `X-Request-Id` response header and `result._meta.apptira.request_id`; otherwise the server generates a ULID.
- Errors: `-32700` parse, `-32600` invalid request, `-32601` unknown method, `-32602` invalid params, `-32603` internal, `-32029` rate limited. Errors never include stack traces, SQL or internal paths.

## 5. Example output (示例输出 · sample)

**示例输出（sample，仅展示格式，非真实抓取）** — current live data may be empty; `data_status:"empty"` with `items:[]` is the expected honest response until real approved entries exist.

```json
{
  "data_status": "live",
  "generated_at": "2026-12-25T06:00:00.000Z",
  "request_id": "01JEXAMPLE0000000000000000",
  "mcp_version": "0.1.0",
  "items": [
    {
      "id": "sample-item-1",
      "entity_name": "Example App",
      "category": "ai-agent",
      "platform": "github",
      "observed_at": "2026-12-25T02:00:00.000Z",
      "metrics": { "stars": 1200 },
      "evidence_label": "证据",
      "source_url": "https://github.com/example/repo",
      "page_url": "https://apptira.com/market-pulse/example-slug",
      "summary": "Sample summary showing the response shape only."
    }
  ],
  "citations": [{ "title": "Example App source", "url": "https://github.com/example/repo" }],
  "disclaimer": "Sample output for illustration; not a real data fetch."
}
```

More examples (each labeled sample) are in `examples/`.

## 6. Data boundary and disclaimer

- Read-only public data only: published Market Pulse entries, public page summaries/titles/URLs, and methodology. No user tables, waitlist emails, admin data, credentials, raw third-party article bodies, file/code execution, writes or payment operations.
- Evidence labels and source links must be preserved whenever data is quoted. Cite AppTira (`https://apptira.com`) with the canonical `page_url` and keep the original `source_url`.
- Data is informational and research-only, “as is”, without warranty of completeness or accuracy; it is not financial, investment, legal or tax advice. Verify important claims at the original source.
- `sample` and `empty` states must be disclosed to users; never present sample entries as real fetched data.
- Requests to `/mcp` are counted as aggregate `agent_call` events (no prompts, IPs or emails stored); each successful `tools/call` writes one row with idempotency key `agent_call:mcp:<request_id>`.

## 7. Alternatives and limitations

- AppTira does not publish or estimate installs, downloads or revenue. Metrics are public signals only (App Store chart/rating data, GitHub stars/releases, Hacker News points, RSS headline counts).
- Coverage is limited to configured public sources: Apple App Store (US), GitHub repositories, Hacker News and selected public RSS feeds. Google Play, Reddit, X/Twitter, YouTube and Product Hunt are not collected.
- Updates run daily at 02:00 UTC; snapshots are at most once per UTC day, and upstream data may be delayed, revised or incomplete.
- Inferences are interpretations, not facts; confidence and assumptions are included when available.
- For tasks needing full page text, use the canonical public page URL rather than the search tool (which intentionally returns titles, URLs and summaries only).

## 8. Contributing and feedback

- Questions, bug reports and corrections: `kingdom7594@gmail.com` (also listed in `/agent.md` and `get_methodology`).
- Related machine docs: `https://apptira.com/agent.md`, `https://apptira.com/llms.txt`, `https://apptira.com/data-sources`.
- Changes are reviewed for read-only boundaries, no secrets/PII, and envelope consistency.

## 9. License and verification

- MIT — see [LICENSE](LICENSE). Site data remains © original sources and AppTira; quote facts with links only.
- Last verified: 2026-12-26 (UTC).
- Verification commands: `npx skills add kingdom7594/apptira-skills --skill apptira-market-pulse --list`; `curl` initialize / `tools/list` / `tools/call` against the preview Worker; JSON schema checks for `mcp/server.json` and `SKILL.md` frontmatter (`.github/workflows/validate.yml`).
- MCP manifest: `mcp/server.json` (`io.github.kingdom7594/apptira`, remote `https://apptira.com/mcp`).
