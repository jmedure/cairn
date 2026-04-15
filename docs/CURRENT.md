# Current state

Last session: 2026-04-15 — Extracted cairn from the xc-ui-tester pilot into its own repo for the skills.sh ecosystem. v0.1.0 shipped the meta-skill (Setup/Start/End modes), the four-file rule, and templates. **v0.1.1 hotfix:** original frontmatter used `Triggers on: "..."` which strict YAML parsers reject (`: ` is the key-value separator). Rephrased to `Triggers on phrases like "..."` and added `metadata.version`. `npx skills add jmedure/cairn --list` now finds 1 skill. Dogfoods itself — cairn's own ledger lives here.

Open threads:
  - Pre-commit hook to hard-enforce the four-file rule — planned for v0.2
  - `cairn lint` CLI for CI drift detection — planned for v0.3
  - The two-tier skill architecture (meta-skill + project skill) is unprecedented — watch for whether agents pick the right mode without hand-holding

Blocked on: nothing.

Next primitive: **v0.2.0 pre-commit hook**. Detect STATUS-tag flips in staged diffs and block commits that don't include all four files. See [docs/ROADMAP.md](ROADMAP.md) Primitive #1.
