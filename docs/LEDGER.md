# The ledger

This project uses its own **cairn** pattern to orchestrate multi-session work. Yes, cairn dogfoods itself. If the pattern doesn't hold together on the tool that defines it, it won't hold together anywhere.

## Four artifacts

- [`docs/ROADMAP.md`](ROADMAP.md) — **vision**. What cairn wants to become, with `[SHIPPED]` / `[NOT-STARTED]` / `[DEFERRED]` STATUS tags on every primitive.
- [`docs/CURRENT.md`](CURRENT.md) — **present**. One-paragraph session-state snapshot, under 150 words, rewritten at the end of every session. Not append-only — git history is the log.
- [`skills/cairn/SKILL.md`](../skills/cairn/SKILL.md) — **reality**. The actual skill body that agents read at runtime. Versioned via `SKILL_VERSION` in the frontmatter. STATUS tags match ROADMAP.md.
- [`docs/features/`](features/) — **depth**. One brief per user-judged feature (e.g., [`features/listen-mode.md`](features/listen-mode.md)). Canonical answer to "what does this feature do, how does it work, what scope decisions shaped it, what's its test coverage, what's deferred." Edited in place — not append-only. Together the briefs should give a complete picture of what the project does, no code pass required.

## Companion artifact (not part of the four-file rule)

- [`docs/cairn-feedback.md`](cairn-feedback.md) — **listening debt**. Per-repo capture of friction with cairn itself, populated by Mode: Listen. Not part of the atomic-commit rule because capturing feedback isn't shipping a primitive. Curated intentionally by the cairn maintainer when iterating on cairn, by reading across multiple cairn-installed repos.

## The four-file rule

Every commit that ships a primitive touches **four files atomically**:

1. The code itself (for cairn, this is often the skill body or a helper script)
2. `docs/ROADMAP.md` — flip `[NOT-STARTED]` → `[SHIPPED vX.Y]`
3. `docs/CURRENT.md` — rewrite the session-state paragraph
4. `skills/cairn/SKILL.md` — flip the same tag, bump `SKILL_VERSION`

For cairn specifically, files 1 and 4 often collapse into the same file, since the skill body IS the code. That's fine — the discipline is still "all affected files in one atomic commit."

If any of the required files aren't in the commit, **the primitive is not shipped**. It exists as a working-directory change but is invisible to anyone who clones the repo after.

## The five-file rule (when a feature ships with a brief)

When a commit ships a user-judged feature, add a fifth file:

5. `docs/features/<slug>.md` — the brief, new or edited in place.

The brief is **convention, not enforcement**. The difference matters:

- The four-file rule is **atomic and load-bearing**. Any drift = broken state. The ledger lies if any of the four are missing.
- The fifth file is **complete and convention-bearing**. Missing brief = technical debt, not brokenness. The feature still works; it just becomes harder to onboard to once memory fades.

So Mode: End nags but doesn't block. The discipline is to write at ship-time or not at all — briefs written days later are strictly worse, because scope rationales decay within a week. If you genuinely can't write the brief before pushing, ship the four and schedule the brief before your next session.

## Why

Each axis changes at a different cadence. Without discipline:

- The ROADMAP grows a wishlist that has nothing to do with what shipped.
- CURRENT.md becomes a stale manifesto from three months ago.
- The skill body claims primitives exist that were deleted or renamed.

Future-you (or a fresh agent opening this repo cold) reads one of these and trusts it, which wastes tool calls and produces wrong answers. Bundling all affected files into one commit closes the loop: if the ledger says something, the code backs it up.

## Workflow

- **Start of every session:** cairn Mode: Start (auto via skill trigger). Reads CURRENT.md → greps ROADMAP.md for `[IN-PROGRESS]` on H2 primitive headings → `git log --oneline -5` → skims `docs/features/README.md` and reads any briefs referenced by the current work.
- **End of every session:** cairn Mode: End (auto via skill trigger). Asks for a summary paragraph → rewrites CURRENT.md → flips any `[SHIPPED]` tags → bumps `SKILL_VERSION` → asks whether a feature shipped that warrants a brief.
- **Shipping a primitive:** update all four files in one commit.
- **Shipping a feature:** also write or update `docs/features/<slug>.md` in the same commit (convention).

## Why this repo is multi-skill-layout even though it only has one skill

`skills/cairn/SKILL.md` is a directory layout, not a filename. Later primitives (`cairn-setup-wizard`, `cairn-lint`) can be added under `skills/` without restructuring. The skills.sh CLI picks them all up automatically.
