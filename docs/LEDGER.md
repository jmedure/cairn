# The ledger

This project uses its own **cairn** pattern to orchestrate multi-session work. Yes, cairn dogfoods itself. If the pattern doesn't hold together on the tool that defines it, it won't hold together anywhere.

## Three artifacts

- [`docs/ROADMAP.md`](ROADMAP.md) — **vision**. What cairn wants to become, with `[SHIPPED]` / `[NOT-STARTED]` / `[DEFERRED]` STATUS tags on every primitive.
- [`docs/CURRENT.md`](CURRENT.md) — **present**. One-paragraph session-state snapshot, under 150 words, rewritten at the end of every session. Not append-only — git history is the log.
- [`skills/cairn/SKILL.md`](../skills/cairn/SKILL.md) — **reality**. The actual skill body that agents read at runtime. Versioned via `SKILL_VERSION` in the frontmatter. STATUS tags match ROADMAP.md.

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

## Why

Each axis changes at a different cadence. Without discipline:

- The ROADMAP grows a wishlist that has nothing to do with what shipped.
- CURRENT.md becomes a stale manifesto from three months ago.
- The skill body claims primitives exist that were deleted or renamed.

Future-you (or a fresh agent opening this repo cold) reads one of these and trusts it, which wastes tool calls and produces wrong answers. Bundling all affected files into one commit closes the loop: if the ledger says something, the code backs it up.

## Workflow

- **Start of every session:** cairn Mode: Start (auto via skill trigger). Reads CURRENT.md → greps ROADMAP.md for `[IN-PROGRESS]` on H2 primitive headings → `git log --oneline -5`.
- **End of every session:** cairn Mode: End (auto via skill trigger). Asks for a summary paragraph → rewrites CURRENT.md → flips any `[SHIPPED]` tags → bumps `SKILL_VERSION`.
- **Shipping a primitive:** update all affected files in one commit.

## Why this repo is multi-skill-layout even though it only has one skill

`skills/cairn/SKILL.md` is a directory layout, not a filename. Later primitives (`cairn-setup-wizard`, `cairn-lint`) can be added under `skills/` without restructuring. The skills.sh CLI picks them all up automatically.
