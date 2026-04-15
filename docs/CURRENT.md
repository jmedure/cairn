# Current state

Last session: 2026-04-15 — Extracted cairn from the xc-ui-tester pilot into its own standalone repo for publication to the skills.sh ecosystem. v0.1.0 ships with the meta-skill (Setup/Start/End modes), the four-file-rule discipline, full templates for ROADMAP/CURRENT/LEDGER/project-skill scaffolding, and dogfood validation — cairn uses its own ledger. Tightened the Mode: Start grep pattern to exclude Legend-line false positives before publishing.

Open threads:
  - Pre-commit hook to hard-enforce the four-file rule — planned for v0.2
  - `cairn lint` CLI for CI drift detection — planned for v0.3
  - The two-tier skill architecture (meta-skill + project skill) is unprecedented — watch for whether agents pick the right mode without hand-holding

Blocked on: nothing.

Next primitive: **v0.2.0 pre-commit hook**. Detect STATUS-tag flips in staged diffs and block commits that don't include all four files. See [docs/ROADMAP.md](ROADMAP.md) Primitive #1.
