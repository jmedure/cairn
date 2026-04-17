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

One paragraph. What is this feature, what does it do, what problem does it solve. Optimized for skimming — if a reader stops here, they should still be directionally correct.

## Why this exists

Two to five sentences. The motivation. What pain point or vision drove this. What the world looked like before.

## How it works

The mental model + the concrete mechanism. Enough that an agent cold-reading can explain it back. Include code paths, file locations, call sequences. This is the longest section.

## Scope decisions

- Each bullet = one choice that was intentionally made + the rationale in one sentence.
- Load-bearing: this section prevents future sessions from relitigating settled trade-offs.

## Follow-up work

- Bullets. What's deferred. Reference ROADMAP primitives where they exist.
- This is **not** the roadmap — it's the slice of the roadmap that touches this feature.

## Test coverage

- **What's covered** — test files, types (functional / interactive / UI / snapshot), what they assert.
- **Intentionally not covered** — and why. Makes gaps deliberate, not accidental.
- **How to run** — the exact command(s).

## Fit into the product

Two to four sentences. How this connects to the whole. What it unlocks downstream. Which other features depend on or interact with it.

<!-- Optional. Delete this section if the feature has not materially evolved
since first ship. Use it only when an iteration deserves a trail. -->
## Revision history

- **v0.X.Y** — <one-sentence change + reason>
