---
name: save-diagram
description: Validate and save a Mermaid diagram to output/diagrams/. Use only after the user has selected an architecture option.
---

1. Write the Mermaid source to a draft file, for example `/tmp/diagram.mmd`.
2. Run from the repository root:

```bash
python3 skills/save_diagram/save_diagram.py "<diagram-name>" /tmp/diagram.mmd
```

The script prints JSON with the saved path and line count, or a validation error.
