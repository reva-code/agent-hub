---
name: run-python
description: "Execute Python code in a sandboxed subprocess and return stdout/stderr."
---

# Run Python

Use run_python to verify code, compute exact numbers, or transform data. Print the results you need. Files you create land in the task workspace. There is a timeout (max 60s) and no network access should be assumed. pandas is available.

## Tool
Agents with this skill get the `run_python` tool (implementation: `run_python`).

```json
{
  "name": "run_python",
  "description": "Run a Python 3 script and return exit code, stdout and stderr.",
  "parameters": {
    "type": "object",
    "properties": {
      "code": {
        "type": "string"
      },
      "timeout_s": {
        "type": "integer",
        "minimum": 1,
        "maximum": 60
      }
    },
    "required": [
      "code"
    ],
    "additionalProperties": false
  }
}
```

Tags: coding, python, execution, compute, data

_Agent Factory skill `run_python`, version 1._
