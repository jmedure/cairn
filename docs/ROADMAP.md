# Roadmap

> CURRENT: v0.1.0 shipped — see [docs/CURRENT.md](CURRENT.md)

What's on deck for `cairn`. Each primitive should be motivated by a real friction point in the multi-session workflow — if you can't name the pain, don't build it yet.

## Legend

- `[SHIPPED vX.Y]` — built, dogfooded, in the main branch
- `[IN-PROGRESS]` — work started, not yet shipped
- `[NOT-STARTED — target vX.Y]` — planned, next up
- `[DEFERRED]` — on the list, no firm date
- `[EXPERIMENTAL]` — in code but not validated end-to-end

## Where we are  [SHIPPED v0.1.0]

**v0.1 ships:** the meta-skill with three modes (Setup, Start, End), the four-file-rule discipline, and templates for ROADMAP/CURRENT/LEDGER/project-skill scaffolding. Validated end-to-end on `xc-ui-tester` as the pilot project — fresh-session orientation works, setup on an empty repo works, grep patterns are tight.

What's missing: no automation around the rule itself. The skill tells the agent what to do; the discipline still depends on the agent actually doing it.

## Primitive #1 — pre-commit hook enforcing the four-file rule  [NOT-STARTED — target v0.2.0]

**Motivation.** If an agent forgets to update CURRENT.md when shipping code, the ledger drifts silently. The current mitigation is a soft nag in Mode: End. A pre-commit hook turns it into a hard stop.

**Phased plan.**

- **Phase 1: detect shipped primitives.** Inspect staged diff for flips in the project skill's STATUS tags (`[NOT-STARTED]` → `[SHIPPED]`). If any, require `docs/ROADMAP.md`, `docs/CURRENT.md`, and the skill file to all be staged in the same commit.
- **Phase 2: install target.** `cairn install-hook` command that drops a `.git/hooks/pre-commit` shim calling out to a cairn binary.
- **Phase 3: bypass path.** `git commit --no-verify` still works for emergencies, but the hook prints a warning naming which files are out of sync.

**Unlocks:** the rule becomes load-bearing, not aspirational.

## Primitive #2 — `cairn lint` standalone command  [NOT-STARTED — target v0.3.0]

A CLI that reads a repo's ledger files and reports drift: tags in ROADMAP.md that don't match the project skill, primitives in the skill that aren't in the roadmap, CURRENT.md older than N days, SKILL_VERSION that hasn't been bumped since the last `[SHIPPED]` flip. JSON output for CI.

**Unlocks:** CI checks, status-at-a-glance across many projects.

## Primitive #3 — multi-project dashboard  [NOT-STARTED — target v0.4.0]

`cairn status` scans `~/Documents/github/*/docs/CURRENT.md` and prints a one-line summary per project: last session date, current primitive in progress, blocked state. Answers "which of my projects have I forgotten about?" in a single command.

**Unlocks:** portfolio-level awareness for solo devs juggling 5+ long-lived projects.

## Primitive #4 — companion `cairn-setup-wizard` skill  [NOT-STARTED — target v0.5.0]

Interactive scaffolding flow that goes beyond the current Mode: Setup: asks clarifying questions about the project type (CLI tool, web app, library, research code), suggests primitive templates based on the answers, wires up the pre-commit hook automatically, and offers to create the GitHub repo with `gh repo create`. Lives as a second SKILL.md under `skills/cairn-setup-wizard/` in this repo.

**Unlocks:** 5-minute first-time install for cairn on a brand-new project.

## Primitive #5 — automated skill publish  [DEFERRED]

`cairn publish` that validates the skill, bumps the version in frontmatter, tags the commit, pushes, and opens the skills.sh install command for copy-paste. Deferred until manual publish becomes tedious (i.e., after we ship a few versions).

## Design principles (carry forward)

1. **Convention over automation.** The four-file rule is more valuable than any tool that enforces it. Automation is in service of the rule, never a replacement.
2. **Skill body is the source of truth for behavior.** The SKILL.md is what the agent actually reads. Everything else (README, docs) exists to explain the skill to humans.
3. **Dogfood or don't ship.** Every primitive must be used on cairn itself before it's shipped to anyone else. If the pre-commit hook is annoying to us, it'll be annoying to everyone.
4. **Zero-runtime where possible.** No daemon, no server, no background process. Skill instructions + optional git hooks + optional local CLI.
5. **Agent-agnostic.** cairn works in Claude Code first, but the SKILL.md format is shared across the skills.sh ecosystem. Don't hardcode Claude-specific assumptions into the skill body.
