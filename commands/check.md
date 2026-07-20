---
description: Verify this repo's agent context layer is present and not stale
argument-hint: "[repo path]"
allowed-tools: Bash(kit:*), Read
---

Run `kit check $ARGUMENTS`.

Report each failure with the concrete fix:
- stale repository map → `kit sync`
- `TODO` left in AGENTS.md → fill it from the package manifest or CI config
- missing `.ignore` entry → add the path, explain what noise it was leaking

Do not fix anything without saying what you are about to change.
