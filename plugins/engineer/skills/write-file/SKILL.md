---
name: write-file
description: "Save deliverables (reports, code, data) to the task workspace."
---

# Write File

Use write_file to save substantial deliverables (e.g. report.md, script.py) so other agents and the user can access them. Mention the filename in your answer.

## Tool
Agents with this skill get the `write_file` tool (implementation: `write_file`).

```json
{
  "name": "write_file",
  "description": "Write a text file inside the task workspace (relative path).",
  "parameters": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string"
      },
      "content": {
        "type": "string"
      }
    },
    "required": [
      "path",
      "content"
    ],
    "additionalProperties": false
  }
}
```

Tags: files, io, output, deliverable

_Agent Factory skill `write_file`, version 1._
