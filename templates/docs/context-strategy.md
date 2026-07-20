# Context strategy

Why this repo is shaped the way it is, and what to do when the rules do not fit.

## The one rule
Anything an agent would otherwise rediscover every session is written down once.
Anything an agent does not need for *this* task stays out of context.

## Where instructions live
| kind | home |
|---|---|
| canonical rules for all agents | root `AGENTS.md` |
| rules that differ per module | nearest `AGENTS.md`, as a **delta** only |
| agent-specific quirks | `CLAUDE.md` / `.gemini/settings.json` |
| long reference material | `docs/`, loaded on demand |

A nested `AGENTS.md` that repeats the root is worse than no file — it costs tokens
and drifts. Keep them 20–40 lines.

## Budget heuristics
- Locate before reading. Read a line range before a whole file.
- A whole file is fine under ~200 lines; above that, read the part you need.
- Tree overview: `git ls-files | head -100`. Never `ls -R` or `find .`.
- Reviewing a diff: `git diff --stat` first, then only the files that matter.
- Verification is scoped to what you touched. Workspace-wide runs are opt-in.

## Escalation
Start cheap. Escalate only when cheap fails:
1. Locate and read narrowly, low reasoning effort.
2. Still unclear → widen the search, mid effort.
3. Genuinely hard design or a subtle bug → high effort.

Starting at maximum effort for a routine change is the most common waste in practice.

## Keeping this from rotting
`docs/repository-map.md` is generated. A stale map is worse than none, because an
agent will trust it. `kit check` fails CI when it drifts; run `kit sync` to refresh.

When a rule here stops matching reality, fix the rule. Agents follow what is written,
including the parts that are no longer true.
