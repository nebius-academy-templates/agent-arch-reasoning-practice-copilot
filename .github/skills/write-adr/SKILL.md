---
name: write-adr
description: Validate and save a new ADR to output/adrs/. Use only when the user's message contains "write adr", "save adr" or "publish".
---

1. Write the ADR Markdown to a draft file, for example `/tmp/adr_draft.md`.
   It must contain the sections `Context`, `Decision` and `Consequences`.
2. Run from the repository root:

```bash
python3 skills/write_adr/write_adr.py <ADR-ID> "<Title>" /tmp/adr_draft.md
```

The script prints JSON with the saved path, or a validation error.
