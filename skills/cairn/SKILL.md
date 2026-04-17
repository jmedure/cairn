---
name: cairn
description: Maintain vision/reality/present/depth ledgers across long-lived projects where agents work over many sessions. Use whenever the user asks to set up orchestration, project alignment, or session scaffolding on a repo; when entering a repo that contains docs/CURRENT.md and docs/ROADMAP.md (run the session-start ritual); when ending a session, wrapping up, or preparing to commit/push on such a repo (run the session-end ritual — this is also when per-feature briefs at docs/features/<slug>.md are written or updated); or when the user flags friction with cairn itself (run the listen ritual). Triggers on phrases like "set up cairn", "set up alignment", "scaffold this project", "initialize the ledger", "start the session", "what's the state of this project", "wrap up", "end session", "before I push", "before I commit", "update the ledger", "write a brief", "feature brief", "ship the brief", "cairn, note", "log this", "cairn feedback", and on any repo containing docs/CURRENT.md + docs/ROADMAP.md + docs/LEDGER.md.
metadata:
  author: jmedure
  version: "0.2.0"
---

# cairn — session ledger for multi-session projects

cairn solves the multi-session orchestration problem: how a solo dev holds the vision of where a tool is going while facing the reality of what's built, across many sessions and long gaps. It scaffolds four ledger artifacts (`docs/ROADMAP.md`, `docs/CURRENT.md`, `docs/LEDGER.md`, and per-feature briefs under `docs/features/<slug>.md`), a per-repo feedback inbox (`docs/cairn-feedback.md`), and a project skill (`.claude/skills/<name>/SKILL.md`) — all inside the repo, nothing global. Then it runs tight session-start, session-end, and listen rituals that keep them consistent. Trail markers for the next traveler.

## The four-axis model

Every long-lived project drifts on four independent axes:

| Axis | Artifact | Cadence |
|---|---|---|
| **Vision** — what you want it to become | `docs/ROADMAP.md` | Rarely rewritten; priorities shift |
| **Reality** — what the code can do today | Project skill body (`.claude/skills/<name>/SKILL.md`) with `[SHIPPED]` / `[NOT-STARTED]` tags | Changes with every ship |
| **Present** — where you are on the path right now | `docs/CURRENT.md` | Changes every session |
| **Depth** — what each feature is, how it works, why it's scoped this way | `docs/features/<slug>.md` (one brief per user-judged feature) | Written at ship; edited in place on iteration |

If any single artifact goes stale, new sessions burn 15 minutes rebriefing from the wrong picture. The skill enforces atomic updates for the first three axes (the four-file rule) and ritualizes the fourth (the brief, written at session-end as convention, not enforcement).

## Quick reference — when to fire which mode

| User says | Mode |
|---|---|
| "set up cairn", "scaffold this project", first-time install | **Setup** |
| "what's the state?", session just started, cold-reading a repo | **Start** |
| "wrap up", "let's commit", "done for now", "before I push", "write a brief", "feature brief" | **End** |
| "cairn, note: ...", "log this: ...", friction with cairn itself | **Listen** |

## Detecting mode automatically

- Repo has no `docs/LEDGER.md` + user mentions setup/scaffold/alignment → **Setup**
- Repo has `docs/CURRENT.md` + this is the first substantive turn of the session → **Start**
- Repo has `docs/CURRENT.md` + user is wrapping/committing/pushing → **End**
- User flags friction with cairn's own workflow, or prefixes with "cairn, note:" / "log this:" → **Listen**
- Ambiguous → ask the user which mode they want.

---

## Mode: Setup

Fires when a user asks to install cairn on a new repo. Goal: scaffold the three ledger files plus a project skill in ~5 minutes.

**Step 1. Gather the vision.** Ask the user for one paragraph: what is this project trying to become? Don't skip this — the roadmap depends on it.

**Step 2. Ask for the project's short name.** This becomes the project skill name at `.claude/skills/<name>/SKILL.md` and should match any CLI command name if one exists (e.g., `xcui`, `justmd`).

**Step 3. Create `docs/ROADMAP.md`** using the template below. If one already exists, annotate it with STATUS tags instead of overwriting.

**Step 4. Create `docs/CURRENT.md`** using the template below. Initial content is "Last session: <date> — cairn ledger installed. No shipped primitives yet." Keep it under 150 words.

**Step 5. Create `docs/LEDGER.md`** using the template below. Explains the four-axis model, the four-file rule, and the five-file extension to humans browsing the repo cold.

**Step 5a. Scaffold `docs/features/`** with two files using the templates below: `_template.md` (the brief skeleton agents copy from when writing a new brief) and `README.md` (the index of briefs, hand-maintained, alphabetical). Both are committed. The directory starts empty of real briefs — they accumulate as features ship.

**Step 6. Create `docs/cairn-feedback.md`** with the feedback-header template from Mode: Listen. Substitute `<repo-name>` with the repo's basename. This seeds the per-repo feedback inbox so Listen mode has a place to write from day one.

**Step 6a. Add `docs/cairn-feedback.md` to `.gitignore`.** Feedback is gitignored by default — it's candid notes, not curated knowledge. If `.gitignore` exists, append the line (after a blank line + `# cairn` comment if the section doesn't exist yet). If not, create `.gitignore` with just that entry. Users who want the feedback committed can remove the line later.

**Step 7. Scaffold the project skill** at `.claude/skills/<name>/SKILL.md`. Use the project-skill template below. Leave `[NOT-STARTED]` stubs for every primitive in the roadmap. First line of the body: "Always first: invoke cairn Mode: Start if `docs/CURRENT.md` exists."

**Step 8. Show the user the generated files** for review before committing. Do NOT auto-commit — the user may want to tweak the vision paragraph or primitive list.

---

## Mode: Session start

Fires automatically when entering a repo that has `docs/CURRENT.md`. Goal: orient in under 90 seconds without re-reading the whole codebase.

**The ritual:**

1. **Read `docs/CURRENT.md`** — what shipped last session, what's next, what's blocked. This is the authoritative snapshot of where you are.
2. **Grep `docs/ROADMAP.md` for `[IN-PROGRESS]` on H2 primitive headings** — what's active right now. Use `grep -n '^## .*\[IN-PROGRESS\]' docs/ROADMAP.md` so the Legend line (which lists tag names) doesn't false-positive. If nothing matches, read the top-most `[NOT-STARTED]` primitive instead.
3. **`git log --oneline -5`** — what landed recently. Cross-check against CURRENT.md; if the log shows commits CURRENT.md doesn't know about, the ledger is stale — flag it.
3a. **Skim `docs/features/README.md`** if it exists. The index is a one-liner per brief — enough to know what's available without reading them all. For any brief slug mentioned in CURRENT.md's Open threads or in the body of the current `[IN-PROGRESS]` primitive, read the full brief now. Don't read every brief — the index is for targeted lookup.
4. **If a project skill exists** at `.claude/skills/<repo-name>/SKILL.md`, its body IS the capability map. You don't need to re-derive it from source.
5. **Now start the user's task** with full context, without burning tool calls on rediscovery.

Before recommending any primitive from the skill body: confirm its status tag is `[SHIPPED]`, not `[NOT-STARTED]`. Never pretend an unshipped primitive works.

---

## Mode: Session end

Fires when the user says "wrap up", "done for now", "let's commit", "before I push", or when you are about to create a commit on a ledger repo. Goal: keep vision/reality/present in sync, in ~2 minutes.

**The ritual:**

1. **Ask the user for the session summary paragraph:** "One paragraph — what landed, what's next, what's blocked?" Keep it under 150 words. This is the new `docs/CURRENT.md`.
2. **Rewrite `docs/CURRENT.md` in place** with that paragraph. Overwrite; don't append. The file is a snapshot, not a log. Git history is the log.
3. **If any primitive shipped this session:**
   a. Flip `[NOT-STARTED]` → `[SHIPPED vX.Y]` in `docs/ROADMAP.md` for each shipped primitive.
   b. Flip the matching tag in the project skill's body (`.claude/skills/<name>/SKILL.md`).
   c. Bump `SKILL_VERSION` in the project skill's frontmatter.
3a. **Ask: did a user-facing feature ship that warrants a brief?** Granularity is user-judged — some primitives are too small for a brief, some features span primitives. If yes:
   a. Create or edit `docs/features/<slug>.md`. Use kebab-case for the slug. Copy the structure from `docs/features/_template.md`.
   b. Fill every section. **Test coverage is required** — if the feature has no tests, say so explicitly under "Intentionally not covered."
   c. Update `docs/features/README.md` index if the brief is new (insert alphabetically with a one-liner).
   d. Set frontmatter `last_updated` to today. Set `shipped_in` only on first ship — it never changes after that.
   e. Stage the brief into the same commit as the code (the five-file rule — see below).
3b. **Soft nag** if the diff shows a user-facing change but no brief was written or updated: "You shipped a feature but didn't write a brief. Future sessions will reverse-engineer scope decisions from code. Write one?" Convention only — don't block.
4. **Stage the doc updates into the same commit as the code.** Never make a separate "docs cleanup" commit — the four-file rule requires atomicity. If you already committed the code, amend or add a fixup commit that squashes before push.
5. **Soft nag** if CURRENT.md wasn't touched in this session but code did land: "You shipped code but didn't update CURRENT.md — future sessions won't know what changed. Update it?"

---

## Mode: Listen

Fires when the user flags friction with cairn itself — "cairn, note: X", "log this: Y", or any observation that cairn's workflow got in their way. Goal: per-repo capture without interrogating.

This mode exists because cairn is young and needs to learn from real use. Feedback lives **per-repo** — each installed-in project accumulates its own feedback file because the friction you hit depends on the shape of the repo you're in. When iterating on cairn itself, the maintainer visits each cairn-installed repo and reads across them.

**The ritual:**

1. **Locate the cairn-installed repo.** Run `git rev-parse --show-toplevel` to find the repo root. Verify `docs/LEDGER.md` exists there — that's the marker that cairn is installed. If it doesn't, respond: "cairn isn't installed in this repo — run Setup first, or say `cairn, note (global)` if you really want a scratch note." Do NOT silently create orphan files.
2. **Append to `<repo-root>/docs/cairn-feedback.md`** — newest at top. If the file doesn't exist, create it with the header below.
3. **Entry format:**
   ```
   ## YYYY-MM-DD
   <user's observation verbatim>
   ```
   No repo name is needed — the file IS the repo's feedback.
4. **Confirm with a one-liner** — "Noted in `docs/cairn-feedback.md`." Nothing more. Do not ask follow-up questions. Do not suggest fixes. Frictionless capture is the whole point.
5. **Do not bump `SKILL_VERSION`**, do not touch `docs/CURRENT.md`, do not invoke the four-file rule. Listen is orthogonal to shipping — it's listening debt accumulating against future cairn work on **this specific repo shape**.

Feedback gets curated separately, intentionally, when the cairn maintainer opens the cairn repo and reads across their installed repos. Never act on it in the session where it was given — that defeats the friction-free promise.

**Feedback file header** (used when creating the file fresh):

```markdown
# cairn feedback — <repo-name>

Friction with cairn observed while working in this repo. Newest entries on top. Contextualized by this repo's shape (size, nature, team). Read across multiple cairn-installed repos when iterating on cairn itself.
```

---

## The four-file rule (and the fifth)

Every commit that ships a primitive touches **four files atomically**:

1. The code itself (e.g., `bin/xcui-click`, `lib/send-input.swift`)
2. `docs/ROADMAP.md` — flip `[NOT-STARTED]` → `[SHIPPED vX.Y]`
3. `docs/CURRENT.md` — rewrite the session-state paragraph
4. `.claude/skills/<name>/SKILL.md` — flip the same tag, bump `SKILL_VERSION`

If any of the four aren't in the commit, **the primitive is not shipped**. It exists as code but is invisible to future agents because the skill, roadmap, and current-state artifacts don't know about it.

**The fifth file: when a feature ships with a brief, add `docs/features/<slug>.md`** (new or edited-in-place). The brief is convention, not enforcement — missing brief is technical debt, not brokenness. But briefs written days after shipping are strictly worse: scope rationales decay within a week. The discipline is to write at ship-time or not at all. The four-file rule is *atomic and load-bearing* (any drift = broken state); the fifth is *complete and convention-bearing* (missing = harder cold-read later).

This rule lives verbatim in `docs/LEDGER.md` so humans browsing the repo cold understand why these files move together.

---

## Templates

### `docs/ROADMAP.md` skeleton

```markdown
# Roadmap

> CURRENT: v<X.Y> shipped — see docs/CURRENT.md

## Legend
- `[SHIPPED vX.Y]` — built, dogfooded, in the main branch
- `[IN-PROGRESS]` — work started, not yet shipped
- `[NOT-STARTED — target vX.Y]` — planned, next up
- `[DEFERRED]` — on the list, no firm date
- `[EXPERIMENTAL]` — in code but not validated end-to-end

## Where we are
(one paragraph — the same scope as CURRENT.md but focused on vision, not session state)

## Primitive #1 — <name>  [NOT-STARTED — target v0.2]
(motivation, phased plan, gotchas, unlocks)

## Primitive #2 — <name>  [NOT-STARTED — target v0.3]
...
```

### `docs/CURRENT.md` skeleton

```markdown
# Current state

Last session: <YYYY-MM-DD> — <one-sentence summary of what landed>.

<One short paragraph of what's built now.>

Open threads:
  - <thing half-done or stubbed>
  - <thing someone wanted but we punted on>

Blocked on: <thing, or "nothing">.

Next primitive: v<X.Y> — <name>. See docs/ROADMAP.md Primitive #N.
```

Target: under 150 words. If it grows longer, you're using it as a log — stop, and trust git history instead.

### `docs/LEDGER.md` skeleton

```markdown
# The ledger

This project uses the cairn pattern to orchestrate multi-session work.

## Four artifacts

- `docs/ROADMAP.md` — vision (what we want to build, with STATUS tags)
- `docs/CURRENT.md` — present (one-paragraph state, rewritten each session)
- `.claude/skills/<name>/SKILL.md` — recipes (versioned, [SHIPPED] / [NOT-STARTED])
- `docs/features/<slug>.md` — depth (one brief per user-judged feature; what it
  is, how it works, scope decisions, follow-ups, test coverage, fit; edited
  in place)

## The four-file rule

Every commit that ships a primitive touches FOUR files atomically:
1. The code itself
2. docs/ROADMAP.md — flip [NOT-STARTED] → [SHIPPED vX.Y]
3. docs/CURRENT.md — rewrite the session-state paragraph
4. .claude/skills/<name>/SKILL.md — flip the same tag, bump SKILL_VERSION

If any of the four aren't in the commit, the primitive is NOT shipped. It
exists as code but is invisible to future agents because the skill,
roadmap, and current-state artifacts don't know about it.

## The five-file rule (when a feature ships with a brief)

When a commit ships a user-judged feature, add a fifth file:

5. docs/features/<slug>.md — the brief (new or edited in place)

The brief is convention, not enforcement. The four-file rule is atomic and
load-bearing (any drift = broken state). The fifth file is complete and
convention-bearing (missing = harder cold-read later, not broken). A
shipped feature without a brief still works; it just becomes harder to
onboard to once memory fades. Write at ship-time or not at all.

## Why

Vision, reality, present, and depth drift independently. If any single
artifact goes stale, new sessions burn 15 minutes rebriefing from the
wrong picture. The four-file rule keeps the first three atomic; the
fifth file is the canonical per-feature record so cold-readers can
understand any feature without a full code pass.

## Workflow

- Start of every session: cairn Mode: Start (auto via skill)
- End of every session: cairn Mode: End (auto via skill — also prompts
  for a brief if a feature shipped)
- Ship a primitive: update all four files in one commit
- Ship a feature: also write or update docs/features/<slug>.md in the
  same commit (convention)
```

### Project skill skeleton (`.claude/skills/<name>/SKILL.md`)

```markdown
---
name: <name>
description: <one sentence about what the project does>. Use whenever <trigger contexts>. Triggers on: <keyword list>, and any repo containing <root marker file>.
version: 0.1.0
---

# <name> — <tagline>

SKILL_VERSION: 0.1.0
REQUIRES: <tool> >= 0.1.0

## Always first
1. If the repo has `docs/CURRENT.md`, invoke cairn Mode: Start ritual.
2. Verify <root-marker> exists; if not, offer to scaffold.
3. <project-specific pre-flight>

## Quick reference — the primitives
| Command | What it does | Status |
|---|---|---|
| <cmd> | ... | [SHIPPED v0.1] |
| <cmd> | ... | [NOT-STARTED v0.2] |

## [SHIPPED v0.1] <category>
(recipes, gotchas)

## [NOT-STARTED v0.2] <category>
(spec only; do NOT pretend to run these commands)

## Common mistakes
| Mistake | Fix |
|---|---|
```

### `docs/features/_template.md` skeleton

```markdown
---
slug: <kebab-case-slug>
title: <Title Case name of the feature>
status: shipped         # shipped | evolving | deprecated
shipped_in: v0.X.Y      # first version this feature landed; never changes after first ship
last_updated: <YYYY-MM-DD>
related_primitives:     # ROADMAP H2 entries this rolls up from; empty list legal
  - "Primitive #N — <name>"
related_features: []    # other briefs with tight coupling
---

# <Title>

## Summary
One paragraph. What is this feature, what does it do, what problem does it
solve. Optimized for skimming — if a reader stops here, they're directionally
correct.

## Why this exists
Two to five sentences. The motivation. What pain point or vision drove this.
What the world looked like before.

## How it works
The mental model + the concrete mechanism. Enough that an agent cold-reading
can explain it back. Include code paths, file locations, call sequences. This
is the longest section.

## Scope decisions
- Each bullet = one choice that was intentionally made + the rationale in one sentence.
- Load-bearing: this section prevents future sessions from relitigating settled trade-offs.

## Follow-up work
- Bullets. What's deferred. Reference ROADMAP primitives where they exist.
- This is NOT the roadmap — it's the slice of the roadmap that touches this feature.

## Test coverage
- **What's covered** — test files, types (functional / interactive / UI / snapshot), what they assert.
- **Intentionally not covered** — and why. Makes gaps deliberate, not accidental.
- **How to run** — the exact command(s).

## Fit into the product
Two to four sentences. How this connects to the whole. What it unlocks
downstream. Which other features depend on or interact with it.

<!-- Optional. Delete this section if the feature has not materially evolved
since first ship. Use it only when an iteration deserves a trail. -->
## Revision history
- **v0.X.Y** — <one-sentence change + reason>
```

### `docs/features/README.md` skeleton

```markdown
# Feature briefs

Canonical per-feature documentation. Read these to understand what this
project does and how it works — together they should give a complete
picture without a code pass.

| Brief | Status | Shipped |
|---|---|---|
| <!-- new briefs go here, alphabetical by slug, one row each --> | | |

Conventions:
- Alphabetical by slug.
- Deprecated briefs stay in the list with `status: deprecated` so history
  is discoverable.
- New briefs are added at the same time as the feature ships
  (Session End ritual handles this).
```

---

## Common mistakes

| Mistake | Fix |
|---|---|
| Writing to CURRENT.md as append-only log | Rewrite in place. Short > history. Git is the log. |
| Separating code and docs into different commits | One commit per ship. The four-file rule is atomic. |
| Forgetting to bump `SKILL_VERSION` | Run Mode: End before every push; it catches this. |
| Claiming a `[NOT-STARTED]` primitive is available | Read the tag. If it's not `[SHIPPED]`, it doesn't exist yet. |
| Adding modes to cairn itself without thought | Let the skill evolve, not fork. Four modes cover all observed cases. |
| Writing the skill body without reading ROADMAP.md first | Skill and roadmap must name the same primitives with the same tags. |
| Writing a brief days after shipping | Ship-time or never. Memory decays fast — scope rationales vaporize within a week. |
| Auto 1:1 brief-per-primitive | User decides. Some primitives need no brief; some features span primitives. |
| Appending feature revisions as separate files | Edit in place. Use `## Revision history` inside the brief for material evolution. |
| Briefs as duplicated roadmap entries | Brief = past/present (what shipped, how). Roadmap = future. Don't mirror. |
