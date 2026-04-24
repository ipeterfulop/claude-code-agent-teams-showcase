# Peer review of `hungary-output.md`

Reviewer: fresh Imports-subagent instance (peer review, round-robin per CLAUDE.md §5.7 / §10.3).
Scope: chapter intro + 4 SITC slides (32, 33, 34, 35).

Summary of verification:
- Per-capita rule (§7.1): applied throughout; both HU series and EU-27 benchmark series are `EUR per capita`.
- SITC scope (§7.2): only 32, 33, 34, 35 used; iteration order matches §8.5 (32 -> 33 -> 34 -> 35).
- Chart type (§8.5 Hungary-trend template): Line chart via `vue-chartjs`, x-axis `[2021..2025]`, 4 series per slide (HU imports solid, HU exports solid, EU-27 avg imports dashed, EU-27 avg exports dashed), with `EUR per capita` axis label. Colors correctly pair imports (blue `#1f78b4`) and exports (green `#33a02c`) with Hungary solid and EU-27 dashed, matching the §8.5 styling directive.
- Numeric accuracy: each of the 20 series arrays across the 4 slides was cross-checked against `/tmp/chapter_data.json` `hungary[<sitc>].imports_yearly`, `hungary[<sitc>].exports_yearly`, `eu27_avg[<sitc>].imports_yearly`, `eu27_avg[<sitc>].exports_yearly`. All 80 data points round-trip correctly (e.g. HU34 2022 imports 1171.507 -> 1172, EU27-33 2022 imports 1858.459 -> 1858, HU35 2022 exports 327.628 -> 328). No numeric discrepancies.
- `insufficient data` fallback (§8.5): correctly NOT used; every SITC has HU activity.
- Commentary: every SITC slide has exactly 3 short bullets, within the 2–3 range required by the Hungary-trend template.

Findings below.

### chapter-hungary  [NIT]
The chapter intro's one-sentence subtitle is rendered as a body paragraph directly after the `# Chapter 3 — Hungary` heading rather than as a dedicated `subtitle` schema field (§8.2). Per §8.5 "Chapter intro slides", the intro slide declares `subtitle (GENERATE): one sentence on Hungary's yearly imports/exports per SITC energy category with EU-27 benchmarks". The sentence content matches the spec — this is purely a schema-field-vs-body formatting nit in Slidev Markdown.
Suggested fix: optionally render the sentence as `## <subtitle text>` (or Slidev front-matter `subtitle:`) on `chapter-hungary` so the `subtitle` schema field is explicitly populated.

### hungary-32  [NIT]
Same schema-field concern as the chapter intro: the required subtitle `"Imports vs. exports, 2021–2025, with EU-27 average (per-capita)"` is emitted as a plain paragraph between the H1 and the chart rather than as a distinct `subtitle` per §8.2. The Slidev Hungary-trend template in §8.5 lists `title` and `subtitle` as separate schema fields. Content is correct; layout/formatting-only nit. Same finding applies uniformly to `hungary-33`, `hungary-34`, and `hungary-35` — not repeated per-slide.
Suggested fix: optionally promote the subtitle paragraph to a Slidev `## ...` line or the frontmatter `subtitle:` field on all four SITC slides.

### hungary-32  [NIT]
The chart-region styling uses `class="h-80"` (Tailwind utility for fixed pixel height). §8.5 Hungary-trend template specifies "title + single chart + commentary" with no explicit height directive, and Slidev canvas width is constrained via `canvasWidth: 980` in §8.1, so a responsive chart height would better preserve aspect ratio across slides. Non-blocking; chart still renders and numbers are correct. Same remark applies to `hungary-33`, `hungary-34`, `hungary-35`.
Suggested fix: consider a class like `h-[55%]` or a `max-h-*` utility so the chart scales with the slide body rather than a fixed 20rem box.

### hungary-34  [QUESTION]
Bullet 1 says Hungary is "above the EU-27 mean across every year from 2021 to 2025". Checked against data: 2021 HU 397 vs EU-27 264 (above); 2022 HU 1172 vs EU-27 882 (above); 2023 HU 460 vs EU-27 429 (above, close); 2024 HU 369 vs EU-27 276 (above); 2025 HU 408 vs EU-27 296 (above). The claim checks out, but 2023's gap (460 vs 429) is only ~7% — was the intent to signal how narrow the 2023 margin is vs the other years? Not actionable if the author considers "above in every year" the salient fact.
Suggested fix: optionally add a half-clause noting the 2023 gap narrowed to ~7%; otherwise leave as-is.

### hungary-35  [QUESTION]
Bullet 1 frames Hungary as "roughly 2x the EU-27 average in every year". Ratios from data: 2021 321/180 ≈ 1.78x; 2022 738/380 ≈ 1.94x; 2023 393/171 ≈ 2.29x; 2024 359/157 ≈ 2.29x; 2025 357/167 ≈ 2.14x. The 2021 year is closer to 1.8x than 2x. Minor precision question; "roughly 2x" is defensible given the 2x–2.3x range from 2022 onward.
Suggested fix: optionally soften 2021's framing (e.g., "~1.8–2.3x across the window") or leave as-is if "roughly 2x" is considered accurate enough.

Findings: 0 BLOCKERs, 3 NITs, 2 QUESTIONs
