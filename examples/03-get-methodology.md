# Example 3 — inspect data sources and methodology

Prompt: “Where does AppTira data come from and how accurate is it?”

Tool call:

```json
{"name":"get_methodology","arguments":{}}
```

示例输出（sample，仅展示信封结构，非真实抓取）:

```json
{
  "data_status": "live",
  "generated_at": "2026-12-25T06:00:00.000Z",
  "request_id": "01JEXAMPLE0000000000000002",
  "mcp_version": "0.1.0",
  "items": [
    {
      "id": "methodology",
      "entity_name": "AppTira Market Pulse Methodology",
      "category": "methodology",
      "platform": "web",
      "observed_at": "2026-12-25T06:00:00.000Z",
      "metrics": {"sources": 4, "not_collected": 5},
      "evidence_label": "证据",
      "source_url": "https://apptira.com/data-sources",
      "page_url": "https://apptira.com/data-sources",
      "summary": "Collected public sources, daily 02:00 UTC update cadence, evidence vs inference rules, limitations and citation guidance."
    }
  ],
  "citations": [{"title": "AppTira Market Pulse Methodology page", "url": "https://apptira.com/data-sources"}],
  "disclaimer": "Sample output for illustration; not a real data fetch."
}
```
