# ai-dev-kit

One canonical `AGENTS.md` per repo, thin pointers for every agent that reads it.

Claude Code, Codex, and Gemini CLI each look for a different context file. Maintained
by hand, the three drift into three different sets of rules, and every session
re-discovers the same things: which command runs the tests, where the code lives,
what is not worth reading. This kit writes that down once and points all three at it.

No dependencies beyond `bash` and `git`.

---

## Install

### As a Claude Code plugin (gives you `/ai-dev-kit:init` and friends)

```
/plugin marketplace add ZizzX/ai-dev-kit
/plugin install ai-dev-kit@ai-dev-kit
```

`bin/kit` lands on the Bash tool's PATH automatically, so Claude can call `kit`
directly. Commands: `/ai-dev-kit:init`, `/ai-dev-kit:diff`, `/ai-dev-kit:check`.

Update later:

```
/plugin marketplace update ai-dev-kit
/reload-plugins
```

### As a standalone CLI (works from any agent, or a bare terminal)

```sh
git clone https://github.com/ZizzX/ai-dev-kit.git ~/dev/ai-dev-kit
ln -s ~/dev/ai-dev-kit/bin/kit /usr/local/bin/kit
kit help
```

Both installs can coexist — same script, same behaviour.

---

## Use

```sh
kit init  ~/code/my-repo --dry-run   # show the plan, write nothing
kit init  ~/code/my-repo             # write it
kit diff  ~/code/my-repo             # read-only: what the kit has that you do not
kit check ~/code/my-repo             # CI guard
kit sync  ~/code/my-repo             # regenerate the repository map
```

Nothing is overwritten silently. An existing file with different content gets a `.new`
sibling; an existing symlink or pointer is left alone entirely. `--force` overwrites,
and only when you ask for it.

### Already have your own AGENTS.md?

Start with `kit diff`. It writes nothing and reports, per file, which `##` sections and
which individual rules the kit has that your file lacks:

```
~ AGENTS.md
    missing section: ## Do not read — these burn context and teach nothing
    missing section: ## Task loop
    42 line(s) present in kit, absent here — first few:
      · - Never commit, push, or open a PR unless explicitly asked.
~ .ignore
    51 line(s) present in kit, absent here
+ .gitattributes — absent, kit would add it whole
```

Copy across what you want by hand. The kit deliberately does **not** merge markdown
rules: two spliced instruction sets produce contradictions ("use `rg`" + "use Grep"),
and a self-contradicting AGENTS.md is worse than an incomplete one — the agent picks
one at random.

---

## What lands in the repo

```
AGENTS.md                 canon — the only file you edit by hand
CLAUDE.md                 @AGENTS.md + Claude-only delta (native tools, model routing)
GEMINI.md -> AGENTS.md    symlink
.ignore                   hides generated/vendored paths from rg and fd
.gitattributes            keeps lockfiles and snapshots out of git diff
.claude/settings.json     scoped allow/deny permissions
.gemini/settings.json     points Gemini at AGENTS.md
docs/coding-guidelines.md
docs/context-strategy.md  why the repo is shaped this way
docs/repository-map.md    generated — regenerate with `kit sync`
<module>/AGENTS.md        20–40 line delta per module, never a copy of the root
<module>/CLAUDE.md        symlink to the sibling AGENTS.md
```

Module templates are picked by what is actually in the directory: frontend, backend,
shared package, or infrastructure (which is read-only by default — no applies, no
production paths).

### How each agent finds the canon

| Agent | Mechanism |
|---|---|
| **Codex** | reads `AGENTS.md` natively, merging down the directory tree |
| **Claude Code** | reads `CLAUDE.md`; its first line is `@AGENTS.md`. Nested dirs use a `CLAUDE.md` symlink |
| **Gemini CLI** | `.gemini/settings.json` sets `context.fileName` to `["AGENTS.md", "GEMINI.md"]` |

On filesystems without symlinks the kit writes a one-line pointer file instead.

---

## Agent selection

`--agents=auto` (the default) detects which agents are actually in use — a repo-local
`.claude/` or `.gemini/` directory, or the matching directory in `$HOME`. If it finds
none, it emits all three: an unused five-line pointer costs nothing, a missing one costs
a whole session.

Override with `--agents=all` or `--agents=claude,gemini`.

Codex needs no adapter.

---

## Keeping it from rotting

`docs/repository-map.md` carries a hash of the tree. `kit check` fails when it drifts:

```yaml
- run: kit check
```

A stale map is worse than no map — an agent will trust it and walk into paths that no
longer exist. `kit check` also fails on `TODO` left in the command table, because a
wrong command costs more than a missing one.

---

## Customizing

Templates live in `templates/`. Placeholders (`{{PM}}`, `{{CMD_TEST}}`, `{{STACK}}`, …)
are filled from the detected stack — currently pnpm/npm/yarn/bun, Go, Python, and Rust.

Change a template, then `kit init --force` to re-render. Fork freely; the templates are
opinions, and the opinions that matter are the ones your team will actually follow.

## License

MIT
