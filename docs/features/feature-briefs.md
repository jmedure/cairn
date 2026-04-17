---
slug: feature-briefs
title: Per-feature briefs
status: shipped
shipped_in: v0.2.0
last_updated: 2026-04-17
related_primitives:
  - "Primitive #1 — Per-feature briefs"
related_features:
  - listen-mode
---

# Per-feature briefs

## Summary

A new ledger tier at `docs/features/<slug>.md` — one Markdown brief per user-judged feature, written at ship time, edited in place. Each brief follows a seven-section template (Summary, Why this exists, How it works, Scope decisions, Follow-up work, Test coverage, Fit into the product). Together, the briefs are the canonical answer to "what does this project do, how does it work, what scope decisions shaped it." The vision: read the briefs and you have a complete picture without a code pass.

## Why this exists

Across every long-lived repo, the same artifact kept getting written by hand: a per-feature MD capturing what the feature is, what it does, how it works, what was scoped out, what's deferred, how it fits the product, and (increasingly) what tests cover it. Cairn already captured vision (ROADMAP), present (CURRENT), reality (skill body), and friction (feedback) — but not per-feature depth. As a result, cold-reading a Cairn-installed repo still required a full code pass to understand any specific feature's design rationale or scope decisions, exactly the work Cairn exists to eliminate. Briefs make that knowledge first-class instead of ad-hoc.

## How it works

**Where briefs live.** `docs/features/<slug>.md`. Slug is kebab-case noun phrase (e.g., `listen-mode`, `feature-briefs`). No version numbers in the filename — the brief is a living doc; version goes in frontmatter.

**Template.** `docs/features/_template.md` is the skeleton agents copy when starting a new brief. Frontmatter fields: `slug`, `title`, `status` (shipped / evolving / deprecated), `shipped_in` (first version, never changes), `last_updated`, `related_primitives` (ROADMAP H2s this rolls up from; empty list legal), `related_features`. Body: seven required sections plus an optional `Revision history` section for materially-evolved features.

**Index.** `docs/features/README.md` is hand-maintained, alphabetical, one row per brief with a one-liner. Lets agents skim during Session Start without reading every brief.

**Setup mode** (`skills/cairn/SKILL.md` Step 5a) scaffolds `docs/features/{_template.md, README.md}` as part of the initial Cairn install. Both files are committed; only `docs/cairn-feedback.md` is gitignored.

**Session Start mode** (step 3a) skims `docs/features/README.md` if it exists. For any brief slug mentioned in CURRENT.md's Open threads or in the body of the current `[IN-PROGRESS]` primitive, the agent reads the full brief. The index is for targeted lookup, not bulk consumption.

**Session End mode** (steps 3a/3b) prompts: "Did a user-facing feature ship that warrants a brief?" If yes, the agent creates or edits the brief from the template, fills every section (Test coverage required), updates the index if new, and stages it into the same commit. If the diff suggests a feature shipped without a brief, soft nag fires.

**Five-file rule.** When a feature ships, the four-file rule extends to a fifth file: the brief. The four-file rule is *atomic and load-bearing* (any drift = broken state); the fifth is *complete and convention-bearing* (missing = harder cold-read later, not broken). LEDGER.md explains the distinction.

## Scope decisions

- **Convention over enforcement.** LEDGER declares briefs required for every shipped feature; Session End ritual reminds and soft-nags but does not hard-block. Aligns with Cairn's primary design principle (rule > tool). Hard enforcement (pre-commit hook checking brief presence) is deferred to Primitive #2 as opt-in.
- **User-judged granularity, not auto-1:1 with primitives.** Some primitives are too small for a brief; some user-facing features span multiple primitives. The user decides at Session End. A question to the user beats a heuristic in code.
- **Edit in place, not append-only.** Briefs are living docs. The optional `Revision history` section handles material evolution that deserves a trail without breaking the edit-in-place model. Mirrors how CURRENT.md is rewritten, not appended to.
- **Test coverage is a section in the brief, not a separate artifact.** Briefs are the canonical knowledge artifact; test coverage belongs there alongside scope decisions and follow-ups. Whether tests are required for ship is a per-repo convention LEDGER can be customized to declare — Cairn itself doesn't enforce.
- **Hand-maintained index, not auto-generated.** Filesystem listing alone gives no signal about which briefs are worth reading. A one-liner per brief solves cold-read orientation. Auto-generation from frontmatter is deferred to a future version once briefs accumulate.
- **No mandatory backfill of historical features.** Cairn's principle is "dogfood or don't ship," not "retroactively perfect every historical feature." We dogfood by writing this brief and one for Listen mode. Other v0.1.x work (setup mode, four-file rule, etc.) is flagged in CURRENT.md as deferred backfill — let real need pull briefs into existence.
- **No version numbers in filenames.** The brief is a living doc; the `shipped_in` frontmatter field captures the first ship. Renaming a feature forks the brief (old → `status: deprecated`, new slug takes a fresh file).

## Follow-up work

- **Pre-commit hook brief presence check** — opt-in addition to Primitive #2 (target v0.3.0). When the hook detects a feature-shipping commit, it can also flag missing briefs.
- **`cairn lint` drift checks for briefs** — Primitive #3 (target v0.4.0) gets rules like "ROADMAP primitive marked [SHIPPED] with no brief" and "brief frontmatter `shipped_in` doesn't appear in ROADMAP."
- **Auto-generated `docs/features/README.md` index from frontmatter** — deferred. Hand maintenance is fine while brief count is low.
- **Backfill briefs for v0.1.0–v0.1.1 work** (setup mode, session-start, session-end, four-file rule) — deferred per "let real need pull briefs into existence."

## Test coverage

- **What's covered** — manual dogfooding on the Cairn repo itself. Verification steps are documented in `~/.claude/plans/system-instruction-you-are-working-smooth-stroustrup.md`: Setup on a fresh repo creates `docs/features/{_template.md, README.md}`; Session End on a repo with a feature ship prompts for a brief; Session Start skims the index; Listen mode is unaffected; the dogfood briefs (this one + `listen-mode.md`) satisfy the template.
- **Intentionally not covered** — agent-side trigger detection and template-fill behavior (LLM-mediated; unit tests would assert the wrong thing). The brief template structure itself is editorial, not algorithmic — no unit tests for "does the brief have seven sections."
- **How to run** — install this Cairn version on a fresh scratch repo (`npx skills add jmedure/cairn`), invoke Setup, confirm `docs/features/_template.md` and `docs/features/README.md` exist. Then on this repo, invoke Mode: Start in a fresh session and confirm the agent skims the briefs index. Make a code change, invoke Mode: End, and confirm the brief prompt fires.

## Fit into the product

Briefs complete the four-axis model that Cairn manages: Vision (ROADMAP), Reality (skill body), Present (CURRENT), and now **Depth** (briefs). Together with the four/five-file rule, briefs make Cairn-installed repos genuinely cold-readable — an agent or human entering a repo for the first time can read the briefs index, pick the brief for the feature they care about, and have a complete picture without burning tool calls on code archaeology.

Briefs are also the foundation for downstream Cairn primitives: the pre-commit hook (Primitive #2) gains a brief-presence check; `cairn lint` (Primitive #3) gains drift rules that compare brief frontmatter against ROADMAP status tags. The next time a Cairn user wants to know "is the documentation in sync with the code," briefs will be the artifact they reach for first.
