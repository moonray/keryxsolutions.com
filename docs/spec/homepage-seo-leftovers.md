---
title: "Homepage SEO Leftovers"
issue: 5
repo: keryxsolutions.com
status: draft
---

# Homepage SEO Leftovers

Four deferred homepage findings (2026-10-06 review, live-verified 2026-10-13; operator
deferred 2026-11-05), grounded against `index.html` @ `cf6020a` (single-page site; 24
`img` tags = 1 header logo + 3 featured screenshots (already `loading="lazy"`, `alt=""`)
+ 20 carousel work-card images (no `loading` attr); embla-carousel 8.0.0 translate
carousel; `favicon.ico` exists at site root; no square icon asset exists).

> **Generator fact (r2, found by L5-E1 readiness).** AGENTS.md marks index.html's
> FEATURED_WORK and WORK_CAROUSEL regions as **generated**: `scripts/sync-work-content.mjs`
> renders both from `resources/work-items.json` (slides via `renderSlides`; featured
> cards via `renderFeaturedCards`, hardcoded `alt=""`; no alt field in the data) and
> rewrites the same content into `work.md`. Hand-edits inside those regions revert on the
> next sync — S-001/S-003 changes go **through the generator and its data**, and the
> generated outputs (`index.html` regions + `work.md`) are regeneration results, not
> hand edits. S-002/S-004 touch non-generated markup directly.

> The issue's `lazy="loading"` typo reads as `loading="lazy"` (per its own body text).

## Goals

1. Below-fold images lazy; above-fold stays eager. (S-001)
2. About profile names become real headings with working label wiring, visually unchanged. (S-002)
3. Featured screenshots get truthful descriptive alts. (S-003)
4. Logo gets a ratio-correct width; head gets an icon link that resolves. (S-004)
5. Rendered no-regression proof at mobile + desktop widths. (S-005)

## Non-Goals

- **180×180 apple-touch-icon artwork** — no existing square asset; a link to a
  nonexistent or wrongly-sized asset is worse than none. Deferred with the asset.
- **Carousel rework, new assets, CSS refactors** beyond minimal style pinning (S-002).
- **Multi-page rollout** — the site is a single page (`index.html`); nothing to roll out.

## Proposed Surface

- `scripts/sync-work-content.mjs` — `renderSlides` slide template gains
  `loading="lazy"`; `renderFeaturedCards` renders a per-item alt (`imageAlt ?? ""`).
- `resources/work-items.json` — optional `imageAlt` string on the three featured items.
- Regenerated outputs: `index.html` FEATURED_WORK + WORK_CAROUSEL regions and `work.md`
  (via `node scripts/sync-work-content.mjs` — never hand-edited).
- `index.html` non-generated markup: two `div.profile-name` → `h3` conversions (ids
  preserved), logo `width`, one `<link rel="icon">` in `<head>`, at most a few pinned
  CSS rules if heading defaults change rendering.

## Scenarios

### S-001 — below-fold images lazy, above-fold eager
Given the 20 carousel work-card `img`s lack `loading` and sit below the fold (hero is
text), When the change lands, Then each gains `loading="lazy"` with existing
`width`/`height`/`alt` attributes untouched, and the header logo keeps NO `loading`
attribute (eager). Durable under the generator: the change lives in `renderSlides`, and
re-running `node scripts/sync-work-content.mjs` produces zero diff beyond it.

### S-002 — About profile names are real headings
Given `div.profile-name#about-heading` (Bala) and `div.profile-name#about-krishna-heading`
(Krishna) inside `section#about[aria-labelledby="about-heading"]`, When the change lands,
Then both are `h3` elements with the same ids, `section#about`'s `aria-labelledby` still
resolves to Bala's heading, Krishna's profile block is labelled by its heading, and the
rendered About section is visually unchanged (pin `.profile-name` styles if `h3` browser
defaults alter size/weight/margins).

### S-003 — featured screenshots get truthful alts
Given the 3 `img.ipad-screenshot` (`motorygroup.jpg`, `espritcreations.jpg`, `fwl.jpg`)
inside `aria-hidden` frames have `alt=""`, When the change lands, Then each has a
descriptive alt naming what the screenshot actually depicts (draft pairs from the
featured-project h3s: motorygroup → "Car Dealership Automall" platform, fwl → "Wholesale
Portal", espritcreations → "Online Store"; the implementer verifies each against the
actual image and adjusts wording to what is shown). Frames stay `aria-hidden`; frames' dimensions untouched. Image-search inclusion is
hoped-for, not promised. Durable under the generator: alt text lives in
`work-items.json` (`imageAlt`) rendered by `renderFeaturedCards`; a re-sync neither
drops nor alters it.

### S-004 — logo geometry + icon link that resolves
Given the logo `img` has `height="48"` and no `width`, and the intrinsic asset is
500×156, When the change lands, Then the logo gains `width="154"` (48 × 500/156 ≈
153.8, integer, ratio-preserving — recompute if the asset or height differs), and
`<head>` gains `<link rel="icon" href="/favicon.ico">` (plus `type`/`sizes` only if
truthful for the actual file). No `apple-touch-icon` link (Non-Goal). Every href added
by this issue resolves — no 404s.

### S-005 — rendered no-regression proof (user-testing gate)
Given the changed page served locally, When exercised in a real browser at 375px and
1440px, Then: the carousel cycles with no persistent blank slots (lazy pop-in on first
pass is acceptable and recorded); the About section renders identically to the
pre-change capture; the logo renders at its correct size with no layout shift; the
console is clean; no network request 404s (including `/favicon.ico`). Screenshots at
both widths for: hero, carousel mid-scroll, About, header. The LCP element remains the
text hero (no above-fold image became lazy).

## Open Questions

- None blocking. (S-003 wording is implementer-verified against the actual screenshots;
  operator review of final alt wording is noted at closeout.)
