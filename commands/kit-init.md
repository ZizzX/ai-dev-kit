---
description: Scaffold the shared AGENTS.md context layer into this repo
argument-hint: "[repo path] [--agents=auto|all|claude,codex,gemini]"
allowed-tools: Bash(~/dev/ai-dev-kit/bin/kit:*), Read, Edit
---

Run the scaffolder in dry-run first, show the user the plan, then apply it.

1. `~/dev/ai-dev-kit/bin/kit init $ARGUMENTS --dry-run`
2. Summarize what it detected and what it would write. If the detected commands look
   wrong, say so — wrong commands in AGENTS.md are worse than a TODO.
3. Ask for confirmation, then re-run without `--dry-run`.
4. Open the generated `AGENTS.md` and fill in every remaining `TODO` using what you
   can verify from the repo itself. Do not invent commands that are not in the
   package manifest or the CI config.
5. Finish with `~/dev/ai-dev-kit/bin/kit check` and report the result.

Do not commit anything.
