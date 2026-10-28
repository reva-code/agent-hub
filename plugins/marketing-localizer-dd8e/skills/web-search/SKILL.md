---
name: web-search
description: "Search the web for current information and sources."
---

# Web Search

Use web_search to find facts and sources. Run several focused queries rather than one broad one. Cite the URLs you relied on. If results are marked [stub], say sources were not verified.

## Tool
Agents with this skill get the `web_search` tool (implementation: `web_search`).

```json
{
  "name": "web_search",
  "description": "Search the web. Returns titles, URLs and snippets.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string"
      },
      "max_results": {
        "type": "integer",
        "minimum": 1,
        "maximum": 10
      }
    },
    "required": [
      "query"
    ],
    "additionalProperties": false
  }
}
```

Tags: research, search, web, information

_Agent Factory skill `web_search`, version 1._
