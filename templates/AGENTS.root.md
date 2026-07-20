# AGENTS.md

Canonical instructions for every coding agent in this repo (Claude, Codex, Gemini).
Other agent files are thin pointers to this one — edit **here**, never fork.

## Stack
{{STACK}}

## Commands — use only these
| task | command |
|---|---|
| install | `{{PM_INSTALL}}` |
| dev | `{{CMD_DEV}}` |
| typecheck | `{{CMD_TYPECHECK}}` |
| lint | `{{CMD_LINT}}` |
| test | `{{CMD_TEST}}` |
| build | `{{CMD_BUILD}}` |

Scope every command to the package you touched, never the whole workspace.
Never run: package-manager upgrades, `--force`, a different package manager, `rm -rf`.

## Discovery — locate, then search, then read
Never read a file you have not first located. Never read a file "to see what's in it".

| task | Claude | Codex / Gemini |
|---|---|---|
| find a file | `Glob` | `fd -t f '<pat>'` |
| find a symbol | `Grep` | `rg -n '<pat>'` |
| read | `Read` (line range) | `sed -n '40,120p' <file>` |
| tree overview | `Glob` | `git ls-files \| head -100` |
| what changed | `Bash: git diff` | `git diff` |

Banned for everyone: `grep -R`, `find .`, `ls -R`, `cat` on a large file, `bat`.
Read a whole file only when it is under ~200 lines.
`.ignore` already hides generated and vendored paths from `rg`/`fd` — do not opt out of it.

## Task loop
1. Restate the task in one line. Ambiguous? Ask before writing code.
2. Locate 2–3 existing files that already solve a similar problem. Copy their pattern.
3. Change the minimum. Do not refactor code you were not asked to refactor.
4. Verify in order: typecheck → lint → tests, **scoped to what you touched**.
5. Report: files changed · what you verified · what you deliberately left undone.

Stop and ask instead of guessing when: the change spans more than ~5 files, a public
API or DB schema would change, or a test fails for a reason you cannot explain.

## Do not read — these burn context and teach nothing
Lockfiles · `dist/` `build/` `.next/` `out/` · `coverage/` · `node_modules/` · `vendor/`
`**/__generated__/**` · `*.snap` · `*.min.*` · `*.map` · binaries and images
Old migrations (read only the most recent one) · `docs/legacy/`

## Boundaries
- Never commit, push, or open a PR unless explicitly asked.
- Never touch: `*.env*`, secrets, credentials, production infra, release workflows.
- Never run destructive DB or infra operations. `plan`/`dry-run` only.
- Never weaken a test to make it pass. A failing test is a finding, report it.
- Secrets never reach code, logs, or commit messages.

## Style
Match the file you are editing over any rule below.
Types strict, no escape hatches without a `// why:` comment.
Errors carry context; never swallow. Comments explain *why*, not *what*.
Names say what a thing is for, not what it is made of.

## Deeper context — load on demand, not upfront
- Conventions → `docs/coding-guidelines.md`
- Repo layout → `docs/repository-map.md` (generated; if stale, run `kit sync`)
- Context budget rules → `docs/context-strategy.md`
- Module-specific rules → the nearest `AGENTS.md` up the tree
