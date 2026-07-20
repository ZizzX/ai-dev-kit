---
description: Show what the kit would add to a repo that already has its own agent files
argument-hint: "[repo path]"
allowed-tools: Bash(~/dev/ai-dev-kit/bin/kit:*), Read
---

Run `~/dev/ai-dev-kit/bin/kit diff $ARGUMENTS`. It writes nothing.

Then help the user decide what is actually worth adopting:

- Group the missing rules by what they buy: context savings, safety boundaries,
  agent-specific behaviour.
- Call out anything that would **conflict** with a rule the repo already has — those
  must be reconciled, not appended. A self-contradicting AGENTS.md is worse than an
  incomplete one.
- Do not copy anything across until the user says which parts they want.
