# Peer review — `exports-output.md`

Reviewer: fresh Hungary-subagent instance acting as peer reviewer for the Exports chapter. Scope: chapter intro + four SITC category slides (32, 33, 34, 35). Rubric: CLAUDE.md §5.7. Source of truth for numbers: `/tmp/chapter_data.json` (`exports[<sitc>].top5` / `lowest` / `nonzero_count`).

Summary of the draft against the rubric:

- Per-capita rule (§7.1): applied on every ranking slide; units are stated as "EUR per capita (2021–2025 total)" in both axis label and callouts.
- SITC scope (§7.2): only 32, 33, 34, 35 covered; no out-of-scope codes present.
- SITC order (§8.5): slides appear in spec order 32 → 33 → 34 → 35.
- Charting conventions (§7.4, §8.5): Vue + Chart.js only, horizontal bar (`indexAxis: 'y'`), top-N sorted descending, EUR-per-capita axis label, thousands-separator callback on ticks.
- Aggregate reporters (§8.5): no `EU27_2020`, `EU28`, or `EXT_EU27_2020` appear in any chart label.
- Insufficient-data fallback (§8.5): all four categories have `nonzero_count >= 26`, so the fallback is not required, and the draft correctly does not invoke it.
- Slide schema (§8.2): each slide has `id` and `layout` in frontmatter, and renders title (H1) plus one-line subtitle plus body (chart + callouts).
- Chapter intro (§8.5): present as `chapter-exports`, centered, title "Chapter 2 — Exports", subtitle covering top-5 per SITC with highest/lowest callouts.
- Chart numbers cross-checked against `/tmp/chapter_data.json`:
  - `exports-32`: NL 1,511 / LV 868 / EE 597 / PL 439 / CZ 266 — matches (1511.41, 867.53, 597.08, 438.97, 265.83). Lowest MT 0.01 matches 0.005623 (two-decimal rounding). `nonzero_count = 27`.
  - `exports-33`: NL 25,186 / BE 17,861 / LT 7,884 / CY 7,817 / GR 6,360 — matches. Lowest LU 50 matches 49.87. Greece correctly rendered as `GR` (not `EL`). `nonzero_count = 27`.
  - `exports-34`: BE 8,228 / LV 1,472 / EE 1,471 / LT 1,093 / DK 843 — matches. Lowest CY 0.0001 matches 0.000127. `nonzero_count = 27`.
  - `exports-35`: SI 4,336 / EE 1,973 / SK 1,733 / AT 1,677 / DK 1,468 — matches (AT 1,676.63 rounded to 1,677; DK 1,468.07 rounded to 1,468). Lowest MT 16 matches 16.24. `nonzero_count = 26`.

All eight rubric items pass on every slide, and all reported numbers reconcile to the pre-computed dataset within normal rounding. No content, scope, or schema defects surfaced.

The draft passes the rubric. No findings.

Findings: 0 BLOCKERs, 0 NITs, 0 QUESTIONs
