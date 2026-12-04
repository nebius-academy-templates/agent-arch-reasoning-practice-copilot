---
name: list-adrs
description: List all Architecture Decision Records in data/adrs/ as JSON (ID, title, status, date). Use before reading ADRs.
---

Run from the repository root:

```bash
python3 skills/list_adrs/list_adrs.py
```

The script prints a JSON array. Read each ID with the `read-adr` skill.
