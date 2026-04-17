# Current state

Last session: 2026-04-17 — Shipped **per-feature briefs (v0.2.0)**, the fourth ledger tier. Briefs live at `docs/features/<slug>.md`, one per user-judged feature, written at Session End from a seven-section template (Summary, Why this exists, How it works, Scope decisions, Follow-up work, Test coverage, Fit into the product). Setup now scaffolds `docs/features/{_template.md, README.md}`. Session End mode prompts for a brief when a feature ships and soft-nags if the diff suggests one shipped without a brief. LEDGER declares the **five-file rule** (four-file rule + brief, convention-bearing not enforced). Dogfooded: shipped `docs/features/feature-briefs.md` (self-referential) and backfilled `docs/features/listen-mode.md`.

Open threads:

- Pre-commit hook bumped to v0.3.0 (Primitive #2); will also gain an opt-in brief-presence check
- `cairn lint` bumped to v0.4.0 (Primitive #3); will gain brief drift checks (e.g., shipped primitive with no brief)
- Backfill briefs for v0.1.0–v0.1.1 work (setup mode, four-file rule, etc.) — deferred per "let real need pull briefs into existence"
- Listen mode still unvalidated in real use; first feedback entries from JustMD will test trigger phrases

Blocked on: nothing.

Next primitive: install v0.2.0 in JustMD via `npx skills add jmedure/cairn`, write briefs for the search-and-database feature and the separate-vaults feature in that repo to validate the template against real, recently-shipped work.
