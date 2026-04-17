# Current state

Last session: 2026-04-17 — Shipped **Listen mode (v0.1.2)** and reoriented cairn to be **fully project-scoped**. Listen captures friction with cairn into `docs/cairn-feedback.md` inside each installed-in repo (not global — feedback is contextualized by the repo's shape). Feedback is auto-gitignored. Setup scaffolds it as a companion artifact. Also swept the package to remove all global install paths: README recommends only `npx skills add jmedure/cairn` (no `-g`), scaffolded child project skills now land at `./.claude/skills/<name>/` instead of `~/.claude/skills/<name>/`. Philosophical consistency — cairn is per-project, and everything it touches stays in the repo. The sparring thinking behind all of this is at `~/.claude/plans/encapsulated-frolicking-seahorse.md`.

Open threads:
  - Pre-commit hook to hard-enforce the four-file rule — still planned for v0.2
  - `cairn lint` CLI for CI drift detection — planned for v0.3
  - Listen mode unvalidated in real use — first feedback entries from JustMD will test the trigger phrases
  - LEDGER/SKILL templates may still reference global paths in nested templates — sweep on next pass if anything drifts

Blocked on: nothing.

Next primitive: install cairn in JustMD via `npx skills add jmedure/cairn` after pushing v0.1.2, start dogfooding, let real feedback drive v0.2 priority.
