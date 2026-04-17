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

cairn is **per-project by design**. Each repo gets its own pinned copy — the skill body, the ledger artifacts, and the project's captured feedback evolve together and travel with the repo.

```bash
cd your-repo
npx skills add jmedure/cairn
```

This drops `SKILL.md` into `./.claude/skills/cairn/` and makes the skill available to Claude Code and any other agent that supports the skills.sh ecosystem.

Global install (`-g`) is **not recommended** — version drift across projects defeats the point of per-project pinning. If you want cairn on many projects, install it in each; that's the intended workflow.

## Use

Once installed, cairn triggers automatically in four situations:

| Situation | Mode fired |
|---|---|
| "set up cairn on this repo", "scaffold this project" | **Setup** — creates `docs/ROADMAP.md`, `docs/CURRENT.md`, `docs/LEDGER.md`, `docs/features/{_template.md, README.md}`, `docs/cairn-feedback.md`, and a project skill under `.claude/skills/<project>/` |
| Entering a repo that has `docs/CURRENT.md` | **Start** — reads CURRENT → greps ROADMAP → `git log -5` → skims `docs/features/README.md` → orients in under 90 seconds |
| "wrap up", "let's commit", "before I push" | **End** — rewrites CURRENT, flips `[NOT-STARTED]` → `[SHIPPED]` tags, bumps `SKILL_VERSION`, prompts for a per-feature brief if a feature shipped, stages into the same commit |
| "cairn, note: ...", "log this: ...", friction with cairn itself | **Listen** — appends the observation to `docs/cairn-feedback.md` for later curation |

You can also invoke it explicitly: just mention "cairn" in the conversation.

## What gets scaffolded

```
your-repo/
├── .claude/
│   └── skills/<project>/
│       └── SKILL.md          # reality — versioned recipes with matching STATUS tags
├── docs/
│   ├── ROADMAP.md            # vision — primitives tagged [SHIPPED v0.1], [NOT-STARTED v0.2], [DEFERRED]
│   ├── CURRENT.md            # present — one paragraph, <150 words, rewritten every session
│   ├── LEDGER.md             # rules — explains the four-file rule and the five-file extension to humans
│   ├── features/             # depth — one brief per user-judged feature
│   │   ├── _template.md      # brief skeleton (copy when starting a new brief)
│   │   └── README.md         # index — alphabetical, one-liner per brief
│   └── cairn-feedback.md     # per-repo feedback inbox (gitignored by default)
└── .gitignore                # cairn appends `docs/cairn-feedback.md` here
```

Everything lives inside the repo. No files placed under `~/.claude/` — install, scaffold, and feedback all stay project-local.

## The four-file rule

Every commit that ships a primitive touches **four files atomically**:

1. The code itself
2. `docs/ROADMAP.md` — flip `[NOT-STARTED]` → `[SHIPPED vX.Y]`
3. `docs/CURRENT.md` — rewrite the session-state paragraph
4. `.claude/skills/<project>/SKILL.md` — flip the same tag, bump `SKILL_VERSION`

If any of the four aren't in the commit, **the primitive is not shipped**. It exists as code but is invisible to future agents.

This is the whole discipline. cairn's four modes are just automation around enforcing it.

## Per-feature briefs

When a feature ships, the four-file rule extends to a **fifth file**: a per-feature brief at `docs/features/<slug>.md`. The brief is the canonical answer to "what does this feature do, how does it work, what scope decisions shaped it, what tests cover it, what's deferred." Together the briefs are designed so that reading them gives a complete picture of the project, no code pass required.

Briefs follow a seven-section template — Summary, Why this exists, How it works, Scope decisions, Follow-up work, Test coverage, Fit into the product. Granularity is user-judged (some primitives are too small for a brief; some features span primitives). Mode: End prompts for the brief at session-end and soft-nags if the diff suggests a feature shipped without one.

Unlike the four-file rule, briefs are **convention, not enforcement** — missing brief is technical debt, not brokenness. See [`docs/features/feature-briefs.md`](docs/features/feature-briefs.md) for the brief on the brief system itself, and [`docs/features/listen-mode.md`](docs/features/listen-mode.md) for an example.

## Dogfooding

cairn uses its own ledger. See [docs/CURRENT.md](docs/CURRENT.md) for the current session state, [docs/ROADMAP.md](docs/ROADMAP.md) for what's shipped and what's planned, and [docs/LEDGER.md](docs/LEDGER.md) for the rules.

## License

MIT — see [LICENSE](LICENSE).
