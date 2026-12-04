---
name: read-adr
description: Read the full Markdown of one Architecture Decision Record by ID (for example ADR-001).
---

Run from the repository root:

```bash
python3 skills/read_adr/read_adr.py <ADR-ID>
```

The script prints JSON with `id`, `filename` and `body`, or `{"error": ...}`.
