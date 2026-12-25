# Example 2 — search public AppTira pages

Prompt: “Find AppTira's ASO checklist page.”

Tool call:

```json
{"name":"search_pages","arguments":{"query":"checklist","type":"aso","limit":5}}
```

示例输出（sample，仅展示信封结构，非真实抓取）:

```json
{
  "data_status": "live",
  "generated_at": "2026-12-25T06:00:00.000Z",
  "request_id": "01JEXAMPLE0000000000000001",
  "mcp_version": "0.1.0",
  "items": [
    {
      "id": "page:aso-checklist",
      "entity_name": "App Store Optimization Checklist: Step-by-Step Audit",
      "category": "aso",
      "platform": "web",
      "observed_at": "2026-12-25T06:00:00.000Z",
      "metrics": {},
      "evidence_label": "证据",
      "source_url": "https://apptira.com/app-store-optimization/checklist",
      "page_url": "https://apptira.com/app-store-optimization/checklist",
      "summary": "Sample summary; response returns titles, URLs and summaries only."
    }
  ],
  "citations": [{"title": "App Store Optimization Checklist: Step-by-Step Audit page", "url": "https://apptira.com/app-store-optimization/checklist"}],
  "disclaimer": "Sample output for illustration; not a real data fetch."
}
```
