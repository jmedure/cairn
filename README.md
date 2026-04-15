# cairn

**Session ledgers for multi-session AI projects.** Trail markers for the next traveler.

cairn is an agent skill that keeps long-lived AI-assisted projects coherent across many sessions and long gaps. It scaffolds three artifacts into a repo and runs tight start/end rituals that keep them atomic with the code.

## The problem

When you work on a project over many sessions — weeks or months apart — three things drift independently:

| Axis | Changes | Goes stale as |
|---|---|---|
| **Vision** — what you want it to become | Rarely rewritten | Priorities shift and the roadmap becomes a wishlist |
| **Reality** — what the code can do today | Every ship | The agent hallucinates primitives that were renamed or deleted |
| **Present** — where you are right now | Every session | A fresh agent burns 15 minutes rebriefing from the wrong picture |

cairn gives each axis its own artifact and enforces atomic updates via a four-file rule.

## Install

```bash
# Install globally (available in every repo)
npx skills add jmedure/cairn -g

# Or install into a single project
npx skills add jmedure/cairn
```

This drops `SKILL.md` into `~/.claude/skills/cairn/` (or `./.claude/skills/cairn/` for project scope) and makes the skill available to Claude Code and any other agent that supports the skills.sh ecosystem.

## Use

Once installed, cairn triggers automatically in three situations:

| Situation | Mode fired |
|---|---|
| "set up cairn on this repo", "scaffold this project" | **Setup** — creates `docs/ROADMAP.md`, `docs/CURRENT.md`, `docs/LEDGER.md`, and a sibling project skill |
| Entering a repo that has `docs/CURRENT.md` | **Start** — reads CURRENT → greps ROADMAP → `git log -5` → orients in under 90 seconds |
| "wrap up", "let's commit", "before I push" | **End** — rewrites CURRENT, flips `[NOT-STARTED]` → `[SHIPPED]` tags, bumps `SKILL_VERSION`, stages into the same commit |

You can also invoke it explicitly: just mention "cairn" in the conversation.

## What gets scaffolded

```
your-repo/
├── docs/
│   ├── ROADMAP.md    # vision — primitives tagged [SHIPPED v0.1], [NOT-STARTED v0.2], [DEFERRED]
│   ├── CURRENT.md    # present — one paragraph, <150 words, rewritten every session
│   └── LEDGER.md     # rules — explains the four-file rule to humans
└── (sibling, outside the repo)
    ~/.claude/skills/<project>/SKILL.md    # reality — versioned recipes with matching STATUS tags
```

## The four-file rule

Every commit that ships a primitive touches **four files atomically**:

1. The code itself
2. `docs/ROADMAP.md` — flip `[NOT-STARTED]` → `[SHIPPED vX.Y]`
3. `docs/CURRENT.md` — rewrite the session-state paragraph
4. `~/.claude/skills/<project>/SKILL.md` — flip the same tag, bump `SKILL_VERSION`

If any of the four aren't in the commit, **the primitive is not shipped**. It exists as code but is invisible to future agents.

This is the whole discipline. cairn's three modes are just automation around enforcing it.

## Dogfooding

cairn uses its own ledger. See [docs/CURRENT.md](docs/CURRENT.md) for the current session state, [docs/ROADMAP.md](docs/ROADMAP.md) for what's shipped and what's planned, and [docs/LEDGER.md](docs/LEDGER.md) for the rules.

## License

MIT — see [LICENSE](LICENSE).
