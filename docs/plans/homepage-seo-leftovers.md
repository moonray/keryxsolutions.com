---
title: "Homepage SEO Leftovers"
issue: 5
spec: docs/spec/homepage-seo-leftovers.md
repo: keryxsolutions.com
status: draft
revision: r2
---

# Deep Plan — Homepage SEO Leftovers (#5)

Change to the site's work-content generator + data, its regenerated outputs, and
non-generated `index.html` markup (+ at most pinned CSS). No new assets. All counts
verified against `index.html` @ `cf6020a`. **r2 mechanism (L5-E1 blocked finding):** the
FEATURED_WORK + WORK_CAROUSEL regions of `index.html` and all of `work.md` are generated
by `scripts/sync-work-content.mjs` from `resources/work-items.json` (AGENTS.md: hand
edits revert) — S-001/S-003 land in the generator/data, never as hand edits.

## Ordered tasks

### T1 — Recon + generated-baseline precheck (read-only; first-safe)
Confirm the inventory end-to-end: 24 `img` tags (1 logo / 3 featured lazy / 20 carousel
work-cards non-lazy); embla-carousel mechanics (translate container — lazy loads on
viewport entry); logo asset dimensions (500×156) and rendered height (48); `favicon.ico`
present at root; current `<head>` has no icon links. **Precheck:** run
`node scripts/sync-work-content.mjs` on the untouched tree and require **zero diff**
(`git status` clean after) — proves the generated baseline is converged before our
changes. Record any drift from the spec's grounding in the progress doc before editing.

### T2 — S-001 lazy attributes (generator)
`renderSlides` slide template emits `loading="lazy"` on slide `img`s (data unchanged);
re-run the sync script to regenerate `index.html` WORK_CAROUSEL + `work.md`. Logo stays
eager. No other attribute changes.

### T3 — S-002 heading conversion
Convert both `div.profile-name` to `h3` keeping ids; keep `section#about`
`aria-labelledby="about-heading"` resolving; label Krishna's profile block; pin
`.profile-name` typography/margins in CSS if `h3` defaults change rendering (compare
against a pre-change screenshot).

### T4 — S-003 alts (data + generator)
View each of the three screenshots; add a truthful `imageAlt` to each featured item in
`resources/work-items.json` using the draft pairs (motorygroup→Automall platform,
fwl→Wholesale Portal, espritcreations→Online Store), adjusted to what the image actually
shows; `renderFeaturedCards` renders `item.imageAlt ?? ""`; re-run the sync script.
Items without `imageAlt` keep `alt=""` (backwards-compatible fallback).

### T5 — S-004 logo + icon link
Add logo `width` recomputed from the actual asset ratio at the existing height; add
`<link rel="icon" href="/favicon.ico">` to `<head>` (truthful `type`/`sizes` only).
Verify `/favicon.ico` exists. No apple-touch-icon.

### T6 — Static validation + durability
Targeted greps: lazy count 23 (20 new + 3 featured), logo `loading` absent, exactly 2
`h3.profile-name`, ids + aria wiring intact, 3 non-empty alts, logo has width+height,
1 icon link. Python `html.parser` pass over `index.html` (well-formed tag soup). Every
added href points at an existing file. **Durability:** re-run
`node scripts/sync-work-content.mjs` — the second run must produce zero diff (the change
is fully generator-owned and idempotent). Record outputs.

### T7 — Conformance matrix
`docs/spec/homepage-seo-leftovers.conformance.md` — every scenario + Proposed Surface
element: Conformed / Diverged / Not-built with evidence; coverage proof audited/unreconciled.

### T8 — Hand-off for user-testing (S-005)
The rendered-browser gate (375px + 1440px, screenshots, console/network, carousel pass,
About visual diff, logo geometry) is run by the ORCHESTRATOR after merge_ready (tool
access + independence); the lane records a ready-to-run checklist + how to serve the
branch locally in the progress doc. S-005 stays open in the matrix until that gate runs.

## Validation routing

T2–T5 verified by T6's greps + parser pass; T7 by inspection; T8 by the orchestrator-run
user-testing gate (chrome-devtools, isolated context, local static server). No automated
test suite exists in this repo (static site).

## Task → scenario traceability

| Scenario | Tasks |
|---|---|
| S-001 | T1, T2, T6 |
| S-002 | T3, T6 |
| S-003 | T4, T6 |
| S-004 | T5, T6 |
| S-005 | T8 (orchestrator), T3/T5 prep |

## Risks / rollback

- **Heading-default visual drift** — caught by T3's pre-change screenshot comparison;
  pinned styles if needed. Rollback: single-commit revert of `index.html` (+ CSS).
- **Carousel lazy pop-in** — embla translates (no clone-rewriting observed); first-pass
  pop-in is acceptable and recorded by the S-005 gate; if the gate shows persistent
  blank slots, revisit lazy on the carousel only (narrow exception, disclosed).
- **Generator rewrites whole regions** (incl. `work.md`) — mitigated by T1's zero-diff
  precheck (converged baseline) and T6's idempotency re-run (zero second-run diff);
  any unintended generated-region change shows up as a diff and blocks.
- **Wrong alt wording** — operator review noted at closeout; wording is cheap to amend.
