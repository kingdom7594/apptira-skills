# Example 1 — list latest Market Pulse entries

Prompt: “What broke out on AppTira Market Pulse today?”

Tool call:

```json
{"name":"list_pulse","arguments":{"limit":5}}
```

示例输出（sample，仅展示信封结构，非真实抓取；当前线上 `empty` 时 `items` 为 `[]`）:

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
      "metrics": {"stars": 1200},
      "evidence_label": "证据",
      "source_url": "https://github.com/example/repo",
      "page_url": "https://apptira.com/market-pulse/example-slug",
      "summary": "Sample summary showing the response shape only."
    }
  ],
  "citations": [{"title": "Example App source", "url": "https://github.com/example/repo"}],
  "disclaimer": "Sample output for illustration; not a real data fetch."
}
```
