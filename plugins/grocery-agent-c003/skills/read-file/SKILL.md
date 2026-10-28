---
name: read-file
description: "Read files from the task workspace or the shared input folder."
---

# Read File

Use read_file to load documents or data by relative path. Files written by other agents in this task are in the same workspace.

## Tool
Agents with this skill get the `read_file` tool (implementation: `read_file`).

```json
{
  "name": "read_file",
  "description": "Read a text file by path relative to the task workspace or shared folder.",
  "parameters": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string"
      }
    },
    "required": [
      "path"
    ],
    "additionalProperties": false
  }
}
```

Tags: files, io, documents, input

_Agent Factory skill `read_file`, version 1._
