# Roadmap

> CURRENT: v0.2.0 shipped — see [docs/CURRENT.md](CURRENT.md)

What's on deck for `cairn`. Each primitive should be motivated by a real friction point in the multi-session workflow — if you can't name the pain, don't build it yet.

## Legend

- `[SHIPPED vX.Y]` — built, dogfooded, in the main branch
- `[IN-PROGRESS]` — work started, not yet shipped
- `[NOT-STARTED — target vX.Y]` — planned, next up
- `[DEFERRED]` — on the list, no firm date
- `[EXPERIMENTAL]` — in code but not validated end-to-end

## Where we are  [SHIPPED v0.2.0]

**v0.1 ships:** the meta-skill with four modes (Setup, Start, End, Listen), the four-file-rule discipline, and templates for ROADMAP/CURRENT/LEDGER/project-skill scaffolding. Validated end-to-end on `xc-ui-tester` as the pilot project — fresh-session orientation works, setup on an empty repo works, grep patterns are tight. v0.1.2 adds **Listen mode** — ambient, per-repo feedback capture into `docs/cairn-feedback.md` so friction with cairn itself accumulates during real use on each installed-in project, contextualized by the repo's shape and curated back into this repo later. Also reoriented the package to be **project-scoped** throughout — install goes into `./.claude/skills/cairn/`, scaffolded child project skills land in `./.claude/skills/<name>/`, no files under `~/.claude/`.

**v0.2.0 adds the fourth ledger tier — per-feature briefs at `docs/features/<slug>.md`.** One brief per user-judged feature, prompted at Session End, with seven canonical sections (Summary, Why this exists, How it works, Scope decisions, Follow-up work, Test coverage, Fit into the product). Briefs are convention-bearing (the four-file rule extends to a fifth file when a feature ships, but missing brief is technical debt, not brokenness). The vision: reading the briefs is enough to understand what the project does and how it works, no code pass required. Dogfooded with two briefs — `feature-briefs.md` (self-referential) and `listen-mode.md` (backfill).

What's missing: no automation around the rules themselves. The skill tells the agent what to do; the discipline still depends on the agent actually doing it.

## Primitive #0 — Listen mode (per-repo feedback)  [SHIPPED v0.1.2]

**Motivation.** Cairn is young and learns from real use. Asking the user to stop mid-session, open the cairn repo, and file structured feedback is too much friction — most observations never get written down. Listen mode captures them ambient to whatever project the user is working on.

**What shipped.** A fourth mode in the skill body. Triggers on "cairn, note: …", "log this: …", or any observation of friction with cairn's workflow. Appends a timestamped entry to **`docs/cairn-feedback.md`** inside the current cairn-installed repo — feedback lives per-repo because friction is contextualized by the repo's shape (solo CLI vs product app vs library generates different observations). Confirms with a one-liner — nothing more. Never interrogates, never suggests fixes. Setup mode now scaffolds the feedback file as a companion artifact. When iterating on cairn, the maintainer reads across multiple installed repos.

**Unlocks:** a real-use validation loop grounded in repo-shape-aware friction, not speculation.

## Primitive #1 — Per-feature briefs  [SHIPPED v0.2.0]

**Motivation.** Every substantive feature ships with an implicit brief in the author's head: what it is, how it works, what was scoped out, what follow-up remains, how it fits into the product. That knowledge evaporates within weeks. Existing ledger artifacts capture vision (ROADMAP), present (CURRENT), reality (skill body), and friction (feedback) — but not this per-feature depth. Without briefs, cold-reading a Cairn-installed repo still requires a full code pass to understand any specific feature's design rationale or scope decisions.

**What shipped.** A new ledger tier: `docs/features/<slug>.md`, one brief per user-judged feature. Seven canonical sections — Summary, Why this exists, How it works, Scope decisions, Follow-up work, Test coverage, Fit into the product — plus an optional Revision history section for materially-evolved features. Setup mode now scaffolds `docs/features/_template.md` and `docs/features/README.md` (the index). Session End mode prompts for a brief when a feature ships and includes a soft nag if the diff suggests one shipped without a brief. LEDGER.md declares the **five-file rule**: when a feature ships, the four-file rule extends to include the brief — convention-bearing, not enforced. Dogfooded with `docs/features/feature-briefs.md` (self-referential) and `docs/features/listen-mode.md` (backfill of v0.1.2's Listen mode).

**Unlocks:** cold-read comprehension in one directory instead of a full code pass; permanent record of scope decisions so future sessions don't relitigate; a forcing function for documenting test coverage per-feature; foundation for future `cairn lint` drift checks (e.g., "ROADMAP primitive marked [SHIPPED] with no brief").

## Primitive #2 — pre-commit hook enforcing the four-file rule  [NOT-STARTED — target v0.3.0]

**Motivation.** If an agent forgets to update CURRENT.md when shipping code, the ledger drifts silently. The current mitigation is a soft nag in Mode: End. A pre-commit hook turns it into a hard stop. Same hook can also (opt-in) check for brief presence when a feature is detected.

**Phased plan.**

- **Phase 1: detect shipped primitives.** Inspect staged diff for flips in the project skill's STATUS tags (`[NOT-STARTED]` → `[SHIPPED]`). If any, require `docs/ROADMAP.md`, `docs/CURRENT.md`, and the skill file to all be staged in the same commit.
- **Phase 2: install target.** `cairn install-hook` command that drops a `.git/hooks/pre-commit` shim calling out to a cairn binary.
- **Phase 3: bypass path.** `git commit --no-verify` still works for emergencies, but the hook prints a warning naming which files are out of sync.
- **Phase 4: opt-in brief check.** If the repo opts in (config flag), the hook also flags commits that look like feature ships without a brief in `docs/features/`.

**Unlocks:** the rule becomes load-bearing, not aspirational.

## Primitive #3 — `cairn lint` standalone command  [NOT-STARTED — target v0.4.0]

A CLI that reads a repo's ledger files and reports drift: tags in ROADMAP.md that don't match the project skill, primitives in the skill that aren't in the roadmap, CURRENT.md older than N days, SKILL_VERSION that hasn't been bumped since the last `[SHIPPED]` flip, ROADMAP primitives marked [SHIPPED] without a corresponding brief in `docs/features/`, brief frontmatter `shipped_in` versions that don't appear in ROADMAP. JSON output for CI.

**Unlocks:** CI checks, status-at-a-glance across many projects.

## Primitive #4 — multi-project dashboard  [NOT-STARTED — target v0.5.0]

`cairn status` scans `~/Documents/github/*/docs/CURRENT.md` and prints a one-line summary per project: last session date, current primitive in progress, blocked state. Answers "which of my projects have I forgotten about?" in a single command.

**Unlocks:** portfolio-level awareness for solo devs juggling 5+ long-lived projects.

## Primitive #5 — companion `cairn-setup-wizard` skill  [NOT-STARTED — target v0.6.0]

Interactive scaffolding flow that goes beyond the current Mode: Setup: asks clarifying questions about the project type (CLI tool, web app, library, research code), suggests primitive templates based on the answers, wires up the pre-commit hook automatically, and offers to create the GitHub repo with `gh repo create`. Lives as a second SKILL.md under `skills/cairn-setup-wizard/` in this repo.

**Unlocks:** 5-minute first-time install for cairn on a brand-new project.

## Primitive #6 — automated skill publish  [DEFERRED]

`cairn publish` that validates the skill, bumps the version in frontmatter, tags the commit, pushes, and opens the skills.sh install command for copy-paste. Deferred until manual publish becomes tedious (i.e., after we ship a few versions).

## Design principles (carry forward)

1. **Convention over automation.** The four-file rule is more valuable than any tool that enforces it. Automation is in service of the rule, never a replacement.
2. **Skill body is the source of truth for behavior.** The SKILL.md is what the agent actually reads. Everything else (README, docs) exists to explain the skill to humans.
3. **Dogfood or don't ship.** Every primitive must be used on cairn itself before it's shipped to anyone else. If the pre-commit hook is annoying to us, it'll be annoying to everyone.
4. **Zero-runtime where possible.** No daemon, no server, no background process. Skill instructions + optional git hooks + optional local CLI.
5. **Agent-agnostic.** cairn works in Claude Code first, but the SKILL.md format is shared across the skills.sh ecosystem. Don't hardcode Claude-specific assumptions into the skill body.
