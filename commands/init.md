---
description: Scaffold the shared AGENTS.md context layer into this repo
argument-hint: "[repo path] [--agents=auto|all|claude,codex,gemini]"
allowed-tools: Bash(kit:*), Read, Edit
---

The `kit` executable is on PATH while this plugin is active.

If the repo already has its own `AGENTS.md`, `.ignore`, or `.claude/` setup, run
`/ai-dev-kit:diff` instead — `init` does not merge into existing files, it writes a
`.new` sibling and leaves yours untouched.

1. `kit init $ARGUMENTS --dry-run`
2. Summarize what it detected and what it would write. If the detected commands look
   wrong, say so — wrong commands in AGENTS.md are worse than a TODO.
3. Ask for confirmation, then re-run without `--dry-run`.
4. Open the generated `AGENTS.md` and fill in every remaining `TODO` using what you
   can verify from the repo itself. Do not invent commands that are not in the
   package manifest or the CI config.
5. Finish with `kit check` and report the result.

Do not commit anything.
