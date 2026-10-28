---
name: data-analysis
description: "Profile CSV datasets and compute descriptive statistics."
---

# Data Analysis

Start with analyze_csv to profile a dataset (columns, types, summary stats). For deeper analysis use run_python if available. Report numbers precisely and explain what they mean.

## Tool
Agents with this skill get the `analyze_csv` tool (implementation: `analyze_csv`).

```json
{
  "name": "analyze_csv",
  "description": "Profile a CSV (by path or inline text): row count, columns, numeric stats, top values.",
  "parameters": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string"
      },
      "csv_text": {
        "type": "string"
      }
    },
    "required": [],
    "additionalProperties": false
  }
}
```

Tags: data, analysis, statistics, csv, analytics

_Agent Factory skill `data_analysis`, version 1._
