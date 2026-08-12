---
name: bulk-reader
description: "Delegate bulk file reading to AiKA. Use when you need to read files >350 lines, answer questions across 3+ files, or summarize large diffs."
---

```bash
${CLAUDE_PLUGIN_ROOT}/scripts/bulk-read --question "<question>" --paths <file1> [<file2> ...]
```

If `CLAUDE_PLUGIN_ROOT` is not set in your environment (e.g. in Cursor), run the script by
its location in this plugin instead: it is `scripts/bulk-read`, two directories up from this
skill file.

Each call is independent. To ask a follow-up, ask again with the same `--paths` — the files
go to AiKA, never into your context, so re-sending them costs you nothing.

Verify specific line numbers or exact values before using them in edits.
