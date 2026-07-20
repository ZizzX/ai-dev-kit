# ai-dev-kit

One canonical `AGENTS.md` per repo, thin pointers for every agent that reads it.
Cuts the context each session has to rediscover, and keeps three agents from drifting
into three different sets of rules.

## Install

```sh
git clone <this> ~/dev/ai-dev-kit
ln -s ~/dev/ai-dev-kit/bin/kit /usr/local/bin/kit   # or add bin/ to PATH
```

Claude Code plugin (optional — gives you `/kit-init` and `/kit-check`):
add `~/dev/ai-dev-kit` as a plugin source, or symlink it into your plugins directory.

## Use

```sh
kit init  ~/code/my-repo --dry-run   # show the plan
kit init  ~/code/my-repo             # write it
kit diff  ~/code/my-repo             # read-only: what the kit has that you do not
kit check ~/code/my-repo             # CI guard
kit sync  ~/code/my-repo             # regenerate the repository map
```

Nothing is overwritten silently: an existing file gets a `.new` sibling instead,
unless you pass `--force`.

## Already have your own AGENTS.md?

Start with `kit diff`. It writes nothing and reports, per file, which `##` sections
and which individual rules the kit has that your file lacks:

```
~ AGENTS.md
    missing section: ## Do not read — these burn context and teach nothing
    missing section: ## Task loop
    42 line(s) present in kit, absent here — first few:
      · - Never commit, push, or open a PR unless explicitly asked.
```

Copy across what you want by hand. The kit deliberately does not merge markdown
rules: two spliced instruction sets produce contradictions ("use rg" + "use Grep"),
and a self-contradicting AGENTS.md is worse than an incomplete one — the agent picks
one at random.

## What lands in the repo

```
AGENTS.md                 canon — the only file you edit by hand
CLAUDE.md                 @AGENTS.md + Claude-only delta (model routing, native tools)
GEMINI.md -> AGENTS.md    symlink
.ignore                   hides generated/vendored paths from rg and fd
.gitattributes            keeps lockfiles and snapshots out of git diff
.claude/settings.json     scoped allow/deny permissions
.gemini/settings.json     points Gemini at AGENTS.md
docs/                     coding-guidelines · repository-map (generated) · context-strategy
<module>/AGENTS.md        20–40 line delta per module, never a copy of the root
<module>/CLAUDE.md        symlink to the sibling AGENTS.md
```

## Agent selection

`--agents=auto` (default) detects which agents are actually in use — a repo-local
`.claude/` / `.gemini/` directory, or the matching home directory. Falls back to all
three. Override with `--agents=all` or `--agents=claude,gemini`.

Codex needs no adapter; it reads `AGENTS.md` natively.

## Keeping it alive

`docs/repository-map.md` carries a hash of the tree. `kit check` fails when it drifts,
so wire it into CI:

```yaml
- run: kit check
```

A stale map is worse than no map — an agent will trust it and walk into paths that
no longer exist.

## Editing

Templates live in `templates/`. Placeholders (`{{PM}}`, `{{CMD_TEST}}`, …) are filled
from the detected stack. Change a template, then `kit init --force` to re-render.
