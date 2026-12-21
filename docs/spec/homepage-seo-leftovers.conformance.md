# Conformance — Homepage SEO Leftovers (#5)

- Spec: `docs/spec/homepage-seo-leftovers.md` @ blob `53dcac01` (contract_commit `69ad93ff`, tuple `website5:hsl@69ad93f`)
- Plan: `docs/plans/homepage-seo-leftovers.md` r2 @ blob `392ed346`
- Implementation: commits `fdc5c50, bbbbaae, a084524, 162529a, eb0407a` on `backlog/5-homepage-seo-leftovers` (implementation base `69ad93ff`)
- Audited: 2026-11-10, L5/E2 loop lane. Validation: T6 structural battery 15/15 + second-run sync idempotency (zero diff) + `node --check`.

## Coverage proof

- `audited`: Goals G1–G5 · Non-Goals · Proposed Surface PS1–PS4 · S-001 · S-002 · S-003 · S-004 · S-005 · Open Questions
- `unreconciled`: [] — no Diverged, no Not-built. S-005 gate **ran and PASSED** (2026-11-10, orchestrator-run per launch contract): chrome-devtools isolated context, branch @ 8765 vs base cf6020a @ 8766, 375px + 1440px — console clean, all requests 200 incl /favicon.ico, carousel zero visible blanks (desktop + mobile cycles), About parity vs base, logo 154×48 ratio-correct eager, zero lazy imgs initially visible. Record: keryxsolutions repo `docs/progress/backlog-5-usertesting/record.md` + screenshots 01–10.

## Goals

| Item | Status | Evidence |
|---|---|---|
| G1 below-fold lazy, above-fold eager (S-001) | **Conformed** | 23 `loading="lazy"` (20 carousel + 3 featured); logo has no `loading` attr (T6 structural) |
| G2 About headings, wiring intact, visually unchanged (S-002) | **Conformed** | 2 `h3.profile-name` with original ids; `section#about` → `about-heading` resolves; Krishna section labelled; `margin-top: 0` pin neutralizes the only leaking h3 default; rendered parity proven at S-005 gate (by design) |
| G3 featured screenshots truthful alts (S-003) | **Conformed** | 3 non-empty alts via `imageAlt` data + generator; wording vision-verified per image; operator review noted at closeout |
| G4 logo ratio-correct width + resolving icon link (S-004) | **Conformed** | `width="154"` (500×156 asset @ height 48, recomputed from actual asset); `<link rel="icon" href="/favicon.ico">`; file exists; no-404 proof at S-005 gate; 2026-12-20 operator-directed: `favicon.ico` converted to a true 6-size ICO (16–256, PNG entries) |
| G5 rendered no-regression proof (S-005) | **Conformed** | Orchestrator-run gate PASSED 2026-11-10 (isolated context, 375+1440, screenshots 01–10 + record in keryxsolutions `docs/progress/backlog-5-usertesting/`): console zero messages; network all-200 incl `/favicon.ico`; carousel 0 visible-not-loaded at both widths; About identical to base; logo eager 154×48; LCP guard — no lazy image initially visible |

## Non-Goals

| Item | Status | Evidence |
|---|---|---|
| 180×180 apple-touch-icon artwork | **Conformed** | No `apple-touch-icon` link anywhere (T6) |
| No carousel rework, new assets, CSS refactors beyond pinning | **Conformed** | Only CSS change is the one-line `.profile-name { margin-top: 0 }` pin; no new binary assets in the diff. 2026-12-20 operator-directed in-place conversion of the existing `favicon.ico` (path unchanged, binary replaced — no new asset added) |
| Multi-page rollout | **Conformed** | Only `index.html` page markup touched |

## Proposed Surface

| Element | Status | Evidence |
|---|---|---|
| `sync-work-content.mjs` — `renderSlides` gains `loading="lazy"`; `renderFeaturedCards` renders per-item alt (`imageAlt ?? ""`) | **Conformed** | `scripts/sync-work-content.mjs` @ `bbbbaae` (slides) + `162529a` (`alt="${escapeHtml(item.imageAlt ?? '')}") |
| `work-items.json` — optional `imageAlt` on the three featured items | **Conformed** | `resources/work-items.json` @ `162529a`; optional field, `REQUIRED_FIELDS` untouched, career items unaffected |
| Regenerated outputs (index.html regions + `work.md`) via the sync script, never hand-edited | **Conformed** | All region changes produced by `node scripts/sync-work-content.mjs` + prettier; second run = zero diff (idempotent); `work.md` byte-unchanged by S-001/S-003 semantics |
| Non-generated markup: h3 conversions (ids preserved), logo `width`, one `<link rel="icon">`, pinned CSS if needed | **Conformed** | `a084524` (h3 ×2 + CSS pin), `eb0407a` (logo width + icon link) |

## Scenarios

| Scenario | Status | Evidence |
|---|---|---|
| S-001 | **Conformed** | 20 carousel imgs lazy, existing `width`/`height`/`alt` untouched; logo eager; durable — lives in `renderSlides`, T6 re-sync zero diff |
| S-002 | **Conformed** | Both `h3` with same ids; label wiring resolves for both sections; visual-unchanged via CSS analysis (all h3 defaults except `margin-block-start` already pinned by `.profile-name`; that one now pinned) + S-005 rendered proof |
| S-003 | **Conformed** | 3 truthful non-empty alts naming what each screenshot depicts (vision-verified); frames stay `aria-hidden`; durable via data + generator. Note: spec's parenthetical draft pairs swap fwl/espritcreations vs the data pairing; the normative implementer-verified clause governs and image content confirms the data pairing |
| S-004 | **Conformed** | `width="154"` recomputed from actual 500×156 asset; exactly 1 icon link; `favicon.ico` exists. Note: 2026-11-10 closeout flagged the file as a 512×512 PNG in an `.ico` name (`type`/`sizes` omitted as not truthful); 2026-12-20 operator decision at review — converted to a genuine multi-size ICO (16/32/48/64/128/256, PNG entries; ffmpeg resize + node container assembly; `file` read-back: 6-icon MS Windows resource). Link tag unchanged; name now truthful |
| S-005 | **Pending (sanctioned-open)** | Implementation-side preconditions complete (T3/T5); orchestrator-run gate post-`merge_ready`; checklist + serve commands in progress doc T8 |

## Open Questions

| Item | Status | Evidence |
|---|---|---|
| "None blocking" (S-003 wording implementer-verified; operator review at closeout) | **Conformed** | No blocking questions existed; wording verified per image (final wording recorded in progress doc); operator review noted |

## Out-of-scope event (disclosed, authorized)

- `fdc5c50` — pre-existing generated-baseline convergence: featured-cta href restored to canonical page-file form `work/motory-group/index.html` per the AGENTS.md `caseStudyUrl` rule, reverting the unconverged generated-region hand-edit `207818c`. Ratified by the escalation principal (Option 1, ground-truth-verified) before landing; disclosed in the commit message for operator review.

## Notes (recorded, no contract action — `contract_maintenance=workflow-only`)

- Plan risk/rollback wording retains r1 phrasing ("single-commit revert of index.html (+ CSS)"); effective rollback = revert the issue commits `fdc5c50..eb0407a`.
- `DESIGN.md` device-frame usage example shows `alt=""`; real featured markup now carries truthful alts (example is generic, value is content-specific) — documentation dry-run proposal only (`doc_edits=false`).
