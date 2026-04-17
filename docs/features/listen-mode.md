---
slug: listen-mode
title: Listen mode (per-repo feedback capture)
status: shipped
shipped_in: v0.1.2
last_updated: 2026-04-17
related_primitives:
  - "Primitive #0 — Listen mode (per-repo feedback)"
related_features:
  - feature-briefs
---

# Listen mode

## Summary

A fourth Cairn mode that captures friction with Cairn itself into a per-repo feedback file (`docs/cairn-feedback.md`). Triggered by phrases like "cairn, note: ..." or "log this: ...", the mode appends a timestamped entry to the local file, confirms with one line, and returns. No interrogation, no follow-up suggestions, no four-file-rule invocation. Exists because Cairn is young and needs ambient signal from real use to evolve.

## Why this exists

Stopping mid-session to file structured feedback is too much friction — most observations never get written down. Asking the user to open the Cairn repo to log a thing they observed in a different repo is worse. Listen makes feedback capture ambient to whatever project the user is working on, contextualized by that repo's shape (a CLI tool generates different friction than a product app or a library). The maintainer reads across repos when iterating on Cairn itself.

## How it works

**Triggers.** "cairn, note: ...", "log this: ...", or any explicit signal from the user that Cairn's workflow is causing friction. Detection is LLM-mediated.

**Locate the repo.** `git rev-parse --show-toplevel` finds the repo root. Verify `docs/LEDGER.md` exists there — that's the "Cairn is installed" marker. If it doesn't, the mode refuses to silently create orphan files and asks the user to either run Setup or use a `cairn, note (global)` escape hatch.

**Append to file.** `<repo-root>/docs/cairn-feedback.md`, newest entry on top. Format:

```
## YYYY-MM-DD
<user's observation verbatim>
```

If the file doesn't exist, the mode creates it with a header (`# cairn feedback — <repo-name>` plus a one-paragraph explanation).

**Confirm and stop.** One-liner confirmation: "Noted in `docs/cairn-feedback.md`." That's it. No questions, no fix suggestions.

**Orthogonal to shipping.** Listen never touches `docs/CURRENT.md`, never bumps `SKILL_VERSION`, never invokes the four-file rule. Feedback is *listening debt* accumulating against future Cairn work — not a primitive ship.

The full mode definition is in `skills/cairn/SKILL.md` under `## Mode: Listen`. Setup mode also scaffolds `docs/cairn-feedback.md` with the standard header and adds it to `.gitignore`.

## Scope decisions

- **Per-repo feedback file, not global.** Friction is contextualized by repo shape; reading across repos is the maintainer's job (when iterating on Cairn itself), not the tool's. Each Cairn install accumulates its own inbox.
- **Gitignored by default.** Raw friction notes aren't curated knowledge — they're pre-prioritization scratch. Users who want feedback committed can remove the line from `.gitignore` later.
- **No follow-up questions.** Frictionless capture is the whole point; any clarifying question kills adoption. Curation happens later, separately, when the maintainer is in the right context.
- **No cross-linking to ROADMAP or CURRENT.** Listen is orthogonal to shipping. Feedback that turns into a roadmap primitive is a maintainer decision, not an in-the-moment auto-promotion.
- **Refuse to write to a repo without `docs/LEDGER.md`.** Avoids creating orphan feedback files in non-Cairn repos. Better to surface the missing install than silently litter.

## Follow-up work

- **Maintainer curation pass.** When iterating on Cairn, read across multiple Cairn-installed repos, turn recurring observations into ROADMAP primitives. Manual for now.
- **`cairn feedback-review` command** — a future CLI that reads all installed repos' feedback files and surfaces themes. Not currently on the roadmap; would slot near `cairn status` (Primitive #4).
- **Backlog of unvalidated trigger phrases.** First real-use feedback entries from JustMD and other dogfood repos will reveal whether "cairn, note:" is the right verb or whether users gravitate to other phrases.

## Test coverage

- **What's covered** — manual dogfooding on the Cairn repo itself. Trigger-phrase detection is LLM-mediated; the file-write behavior is exercised by saying "cairn, note: <observation>" in a Claude Code session and verifying the entry lands in `docs/cairn-feedback.md`.
- **Intentionally not covered** — agent-side trigger detection (LLM behavior; unit testing it would assert the wrong thing). The Setup mode scaffolding of the feedback file + `.gitignore` entry is verified manually as part of new-install verification.
- **How to run** — in a Cairn-installed repo, say `cairn, note: verification test` in a Claude Code session. Confirm a new dated entry appears at the top of `docs/cairn-feedback.md`. Confirm CURRENT.md is unchanged, no `SKILL_VERSION` bump, no other files touched.

## Fit into the product

Listen is the first Cairn mode that isn't about *shipping* — it's about *learning from shipping*. It validates the "per-project by design" thesis by giving each Cairn install a local feedback inbox, contextualized by that repo's shape. The maintainer's read-across-repos curation pass turns ambient friction into evidence-driven primitive prioritization for future Cairn versions.

Together with per-feature briefs (the v0.2.0 sibling shipping at the same time as this brief is written), Listen completes the "knowledge capture" half of Cairn: briefs capture what shipped and why; Listen captures what didn't work and where Cairn got in the way.
