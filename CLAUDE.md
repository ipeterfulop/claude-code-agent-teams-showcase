# COMEXT Analysis — Agent Team Playbook

This file is the single source of truth for the COMEXT analysis workflow and is designed
around a **Claude Code agent team**. It supersedes
`instructions/data-analysis-and-report-generation.md` for agent execution.

The workflow has two phases, executed by a lead orchestrator that dispatches specialized
subagents:

1. **Phase 1** — acquire and prepare COMEXT data and EU population data.
2. **Phase 2** — generate the Slidev report through explicit report-writing subagents.

Read this file top-to-bottom before taking any action. Sections 1–5 define *who does what
and in what order*. Sections 6–9 contain the detailed specifications each task refers back to.

---

## 1. Agent team structure

The team is a single-lead, multi-squad org. The lead never does squad work itself; squads
never coordinate with each other directly — every handoff goes through the lead.

| Role | Count | Responsibility | Tools |
| --- | --- | --- | --- |
| **Lead orchestrator** | 1 | Plans, dispatches tasks, reviews outputs, handles retries, assembles deliverables, reports to user. | Bash, Read, Edit, Write, Agent |
| **Year-download subagent** | 5 (parallel) | Downloads all 12 monthly `.7z` archives for one assigned year via `./download_data.sh <year>`. | Bash |
| **Population subagent** | 1 (parallel with year subagents) | Downloads Eurostat population data and writes `data/eu_population.csv`. | Bash, WebFetch, Write |
| **Normalization subagent** | 1 | Renames URL-encoded filenames under `data/` recursively. | Bash |
| **Unpack subagent** | 1 (per folder, can fan out) | Extracts `.7z` archives with `7z x -y`, deletes archives on success. | Bash |
| **Requirements subagent** | 1 (parallel with other report subagents) | Writes `requirements-output.md` — deck scaffold and Slides 1–5. | Read, Write |
| **Imports subagent** | 1 (parallel) | Writes `imports-output.md` — full Imports chapter. | Read, Write, Bash (data inspection) |
| **Exports subagent** | 1 (parallel) | Writes `exports-output.md` — full Exports chapter. | Read, Write, Bash |
| **Hungary subagent** | 1 (parallel) | Writes `hungary-output.md` — full Hungary chapter. | Read, Write, Bash |
| **Preview subagent** | 1 | Runs `npm install` and `npm run dev`, handles port 3030 conflicts. | Bash |

Rule: every subagent owns exactly one deliverable. The lead is the only role that reads
across deliverables.

---

## 2. Task registry

Each task has a stable ID, a single owner role, declared inputs and outputs, and an
explicit dependency list. A task is *ready* when every task in its dependency list has
completed. The lead must not dispatch a task before it is ready.

### Phase 1 — data acquisition and preparation

| ID | Task | Owner | Inputs | Outputs | Depends on |
| --- | --- | --- | --- | --- | --- |
| **T0** | Ensure `data/` exists at repo root. | Lead | — | `data/` directory | — |
| **T1.2021** | Download COMEXT year 2021. | Year-download subagent | `./download_data.sh` | `data/comext_raw_2021/*.7z` | T0 |
| **T1.2022** | Download COMEXT year 2022. | Year-download subagent | `./download_data.sh` | `data/comext_raw_2022/*.7z` | T0 |
| **T1.2023** | Download COMEXT year 2023. | Year-download subagent | `./download_data.sh` | `data/comext_raw_2023/*.7z` | T0 |
| **T1.2024** | Download COMEXT year 2024. | Year-download subagent | `./download_data.sh` | `data/comext_raw_2024/*.7z` | T0 |
| **T1.2025** | Download COMEXT year 2025. | Year-download subagent | `./download_data.sh` | `data/comext_raw_2025/*.7z` | T0 |
| **T1.POP** | Download EU population data (per Section 6.3). | Population subagent | Eurostat API | `data/eu_population.csv` | T0 |
| **T2** | Normalize URL-encoded filenames under `data/` (per Section 6.4). | Normalization subagent | Files under `data/` | Renamed files in place | T1.2021 … T1.2025 |
| **T3** | Unpack `.7z` archives under `data/` and delete originals on success (per Section 6.5). | Unpack subagent | `data/**/*.7z` | Extracted CSVs in place | T2 |
| **T4** | Phase 1 summary report to user (per Section 6.6). | Lead | T1.*, T2, T3 results | Status message | T3, T1.POP |

### Phase 2 — report generation

| ID | Task | Owner | Inputs | Outputs | Depends on |
| --- | --- | --- | --- | --- | --- |
| **T5** | Create timestamped output folder `reports/comext-analysis-v--<YYYYMMDD>-<HHMM>/`. | Lead | — | Empty output folder | T4 |
| **T6.REQ** | Write `requirements-output.md` (Section 8.4). | Requirements subagent | `docs/comext_investigation.md`, `data/eu_population.csv` | `requirements-output.md` | T5 |
| **T6.IMP** | Write `imports-output.md` (Section 8.5). | Imports subagent | `data/comext_raw_*/*.csv`, `data/eu_population.csv` | `imports-output.md` | T5 |
| **T6.EXP** | Write `exports-output.md` (Section 8.5). | Exports subagent | `data/comext_raw_*/*.csv`, `data/eu_population.csv` | `exports-output.md` | T5 |
| **T6.HUN** | Write `hungary-output.md` (Section 8.5). | Hungary subagent | `data/comext_raw_*/*.csv`, `data/eu_population.csv` | `hungary-output.md` | T5 |
| **T6.5.IMP** | Peer-review `imports-output.md` against §7 and §8.5 using the rubric in §5.7. | Exports subagent (fresh instance) | `imports-output.md`, §7, §8.5, §5.7 rubric | `reviews/review-of-imports.md` | T6.IMP |
| **T6.5.EXP** | Peer-review `exports-output.md` against §7 and §8.5 using the rubric in §5.7. | Hungary subagent (fresh instance) | `exports-output.md`, §7, §8.5, §5.7 rubric | `reviews/review-of-exports.md` | T6.EXP |
| **T6.5.HUN** | Peer-review `hungary-output.md` against §7 and §8.5 using the rubric in §5.7. | Imports subagent (fresh instance) | `hungary-output.md`, §7, §8.5, §5.7 rubric | `reviews/review-of-hungary.md` | T6.HUN |
| **T6.6.IMP** | Apply peer review feedback; rewrite `imports-output.md` in place. | Imports subagent | `imports-output.md`, `reviews/review-of-imports.md` | revised `imports-output.md`, `revisions/imports-revision-notes.md` | T6.5.IMP |
| **T6.6.EXP** | Apply peer review feedback; rewrite `exports-output.md` in place. | Exports subagent | `exports-output.md`, `reviews/review-of-exports.md` | revised `exports-output.md`, `revisions/exports-revision-notes.md` | T6.5.EXP |
| **T6.6.HUN** | Apply peer review feedback; rewrite `hungary-output.md` in place. | Hungary subagent | `hungary-output.md`, `reviews/review-of-hungary.md` | revised `hungary-output.md`, `revisions/hungary-revision-notes.md` | T6.5.HUN |
| **T7** | Assemble final `slides.md` by concatenating outputs in order: requirements, imports, exports, Hungary (using **revised** drafts from T6.6.*). Also write `package.json` and copy any referenced assets. | Lead | T6.REQ output + T6.6.* revised outputs | `slides.md`, `package.json` | T6.REQ, T6.6.IMP, T6.6.EXP, T6.6.HUN |
| **T8** | `npm install`, free port 3030 if busy, `npm run dev` in background (Sections 8.7–8.8). | Preview subagent | Output folder | Running preview | T7 |
| **T9** | Phase 2 summary report to user (Section 8.9). | Lead | T6–T8 results | Status message | T8 |

### Hard gates

- **No Phase 2 task is ready until T4 completes.** Report generation must not start before data acquisition is finished and verified.
- **T6.* tasks must not start until `data/eu_population.csv` exists** — all analysis is per-capita (Section 7.1).
- **T6.5.\* must not start until the corresponding T6.\* draft exists and is well-formed** (passes the lead's schema check).
- **T6.6.\* must not start until the corresponding T6.5.\* review file exists and is well-formed** (uses the rubric in §5.7).
- **T7 must not start until** all four chapter outputs exist (T6.REQ + T6.6.IMP/EXP/HUN), all reviews are filed, and every `BLOCKER` finding is `applied` in the matching revision notes.
- **T8 must not start until T7 has written `slides.md` and `package.json`.**

---

## 3. Dependency graph

```mermaid
flowchart LR
    T0[T0: ensure data/]

    T0 --> T1a[T1.2021]
    T0 --> T1b[T1.2022]
    T0 --> T1c[T1.2023]
    T0 --> T1d[T1.2024]
    T0 --> T1e[T1.2025]
    T0 --> T1pop[T1.POP: population]

    T1a --> T2[T2: normalize names]
    T1b --> T2
    T1c --> T2
    T1d --> T2
    T1e --> T2

    T2 --> T3[T3: unpack .7z]
    T3 --> T4[T4: Phase 1 report]
    T1pop --> T4

    T4 --> T5[T5: create output folder]
    T5 --> T6req[T6.REQ]
    T5 --> T6imp[T6.IMP]
    T5 --> T6exp[T6.EXP]
    T5 --> T6hun[T6.HUN]

    T6imp --> T65imp[T6.5.IMP: peer review by Exports]
    T6exp --> T65exp[T6.5.EXP: peer review by Hungary]
    T6hun --> T65hun[T6.5.HUN: peer review by Imports]

    T65imp --> T66imp[T6.6.IMP: revise]
    T65exp --> T66exp[T6.6.EXP: revise]
    T65hun --> T66hun[T6.6.HUN: revise]

    T6req --> T7[T7: assemble slides.md]
    T66imp --> T7
    T66exp --> T7
    T66hun --> T7

    T7 --> T8[T8: install + preview]
    T8 --> T9[T9: Phase 2 report]
```

**Parallelism waves** — within each wave, tasks run concurrently:

- **Wave A (Phase 1 fan-out)**: T1.2021, T1.2022, T1.2023, T1.2024, T1.2025, T1.POP — six subagents launched in a single dispatch batch.
- **Wave B1 (Phase 2 drafts)**: T6.REQ, T6.IMP, T6.EXP, T6.HUN — four subagents launched in a single dispatch batch.
- **Wave B2 (peer reviews)**: T6.5.IMP, T6.5.EXP, T6.5.HUN — three subagents launched in a single dispatch batch (round-robin assignment, see §5.7 and §10).
- **Wave B3 (revisions)**: T6.6.IMP, T6.6.EXP, T6.6.HUN — three subagents launched in a single dispatch batch.

Everything else is sequential.

---

## 4. Execution playbook (lead orchestrator)

The lead follows this sequence. Steps are numbered to match task IDs.

1. **T0** — check `data/` exists at the repo root; create if missing. Do not delete existing contents.
2. **Wave A** — in a single dispatch, launch T1.2021, T1.2022, T1.2023, T1.2024, T1.2025, **and T1.POP** concurrently. Do not wait for COMEXT downloads before kicking off the population download.
3. Collect results. For any failed task, retry once in a fresh subagent. If a year still fails, stop *that year's* pipeline and continue. If T1.POP still fails, **halt** — Phase 2 cannot start without population data.
4. **T2** — dispatch the normalization subagent.
5. **T3** — dispatch the unpack subagent (or one per folder if fanning out). On archive failure, do not delete `.7z` files in that folder.
6. **T4** — print Phase 1 summary: years downloaded, folders unpacked, population CSV status, any warnings.
7. **T5** — create `reports/comext-analysis-v--<YYYYMMDD>-<HHMM>/` using local 24-hour time.
8. **Wave B1 (drafts)** — in a single dispatch, launch T6.REQ, T6.IMP, T6.EXP, T6.HUN concurrently. Hand each subagent *only its own section* of this playbook plus Sections 6–8 as reference.
9. Schema-check each returned draft (file exists, non-empty, contains the slides its spec requires). Retry malformed drafts once before moving on.
10. **Wave B2 (peer reviews)** — in a single dispatch, launch T6.5.IMP, T6.5.EXP, T6.5.HUN concurrently using the round-robin in §5.7 (Imports↔Exports↔Hungary). Hand each reviewer the peer's draft + §7 + §8.5 + the rubric in §5.7. Reviewers write `reviews/review-of-<peer>.md` only — they must not edit any peer's draft.
11. Schema-check each review file (uses rubric, tags findings as `BLOCKER` / `NIT` / `QUESTION`). Retry malformed reviews once.
12. **Wave B3 (revisions)** — in a single dispatch, re-launch T6.6.IMP, T6.6.EXP, T6.6.HUN concurrently. Each author reads its incoming review file and rewrites its own chapter file in place, plus a `revisions/<chapter>-revision-notes.md` listing every finding with `applied` / `declined: <reason>` / `answered: <answer>`. Every `BLOCKER` MUST be `applied`.
13. Verify each revision: every `BLOCKER` is `applied`, file still passes its original spec. If unresolved, redispatch the author once with the specific blocker quoted.
14. **T7** — concatenate the **revised** outputs in the fixed order: requirements → imports → exports → Hungary. Write `package.json` (with `@slidev/cli` and `slidev-theme-neversink` + `dev`/`build`/`export` scripts). Install any icon sets (e.g., `@iconify-json/mdi`, per Section 8.6).
15. **T8** — dispatch the preview subagent: `npm install`, then handle port 3030 conflicts (`pkill -f slidev` if needed), then `npm run dev` in the background.
16. **T9** — print Phase 2 summary: which subagents succeeded, peer-review outcomes (blockers found and resolved), which outputs were produced (including `reviews/` and `revisions/`), final deck path, preview server status.

---

## 5. Agent teams guideline

This section is the recommended structure and execution model for running this project as
a Claude Code agent team. It applies to this repo but generalizes.

### 5.1 Team topology

Use a **single-lead, star-shaped team**. One orchestrator fans out work to specialized
subagents and fans results back in. Squads never talk to each other directly.

Rationale:
- **Context hygiene**: each subagent gets only the context it needs, keeping its window focused and cheap.
- **Parallelism**: independent tasks run concurrently without coordination overhead.
- **Reviewability**: every handoff is a file or a short report the lead can audit.
- **Retry safety**: failed subagents are respawned without corrupting peer state.

Avoid:
- Subagents spawning further subagents (deep trees are hard to debug and review).
- Subagents that own more than one deliverable (violates the single-writer rule below).
- Cross-squad file edits (two subagents editing the same file = merge hazard).

### 5.2 Decomposition rules

When breaking a workflow into tasks, apply these rules:

1. **One owner per file.** Exactly one subagent writes each output file. The lead is the only role that reads across files.
2. **One deliverable per subagent.** If a subagent would produce two artifacts, split it.
3. **Declare inputs, outputs, dependencies explicitly** (see Section 2). A task without these cannot be safely parallelized.
4. **Prefer parallelism by default.** If two tasks don't share a dependency, run them concurrently.
5. **Gate phases with hard barriers.** Don't let downstream tasks start opportunistically — wait for an explicit "phase complete" signal (T4, T7).
6. **Make every task idempotent.** Re-running must not corrupt prior results (e.g., `wget -c`, skip-if-exists checks).

### 5.3 Dispatch pattern (lead orchestrator)

Use this pattern for each wave:

1. **Brief**: write a self-contained prompt for each subagent. It must not assume any shared conversation history.
2. **Batch**: dispatch all independent subagents of the wave in **a single message** with multiple tool uses, so they actually run in parallel.
3. **Collect**: wait for all to return before starting the next wave.
4. **Review**: verify each output matches its spec. Don't trust summaries — inspect the artifact.
5. **Retry once**: on failure, respawn the subagent with the same brief plus a short failure note. After a second failure, escalate to the user.
6. **Barrier**: once a wave is fully green, record a short phase-complete note and proceed to the next wave.

### 5.4 Subagent prompt template

Every subagent prompt should include, in this order:

- **Role** — one sentence naming the subagent and its single deliverable.
- **Inputs** — exact paths/commands it may read.
- **Output** — exact path it must write.
- **Spec references** — the specific sections of this file it must follow.
- **Success criteria** — a checklist the subagent self-verifies before returning.
- **Non-goals** — what it must *not* touch (especially peer subagents' outputs).

Example (condensed): *"You are the Imports subagent. Read `data/comext_raw_*/*.csv` and
`data/eu_population.csv`. Write exactly one file: `imports-output.md`. Follow Sections
5.4, 5.5, and 7 of AGENTS.md. Do not write any other file. Do not start `npm`. Return
when `imports-output.md` is complete and passes Section 8.5 success criteria."*

### 5.5 Reporting cadence

The lead reports to the user at five fixed moments:

1. After **T0** — "Starting Wave A with 6 subagents (5 year + 1 population)."
2. After **T4** — Phase 1 summary (per Section 6.6).
3. After **Wave B3 (T6.6.\*)** — "Peer review complete: `<N>` blockers found, `<M>` revisions applied across imports/exports/Hungary."
4. After **T7** — "Slides assembled at `<path>`; starting preview."
5. After **T9** — Phase 2 summary (per Section 8.9).

Between these moments, the lead stays quiet unless a subagent fails or the user asks.

### 5.6 Failure handling

- **Subagent failure**: retry once in a fresh subagent with the same brief.
- **Second failure on a non-critical task** (e.g., one year's download): log, continue with the rest.
- **Second failure on a critical task** (e.g., T1.POP, any T6.*, any T6.6.*, T7): halt the phase and surface the error.
- **Empty or malformed review file (T6.5.\*)**: respawn the reviewer once. If it fails again, log the missing review, skip the corresponding T6.6.* revision wave for that chapter, and surface "review missing for `<chapter>`" in the Phase 2 summary so the user can decide whether to accept the original draft.
- **Unaddressed `BLOCKER` in a revision (T6.6.\*)**: redispatch the author once with the specific blocker quoted. If still unaddressed, halt and surface the discrepancy.
- **Partial data**: never fabricate missing values to "save" a slide — follow the `insufficient data` fallback in Section 8.5.

### 5.7 Peer review pattern

The peer review pattern lets specialist subagents critique each other's outputs against a shared rubric, in parallel, before the lead assembles the final deliverable. In this project it is applied to the three analytical chapters (imports, exports, Hungary) and inserts two extra waves — B2 (reviews) and B3 (revisions) — between the draft wave (B1) and the assembly step (T7). The narrative walkthrough lives in §10.

**Properties** — all five must hold to call a coordination flow *cross review*:

1. **Reviewers are peers, not the lead.** A fresh instance of a sibling chapter subagent reviews each draft. The lead schema-checks reviews but does not author them.
2. **Reviews run in parallel.** All reviewers are dispatched in a single batch.
3. **Single-writer rule preserved.** Each reviewer writes exactly one file (`reviews/review-of-<peer>.md`); reviewers never edit the peer's draft.
4. **Fixed rubric.** Reviewers do not free-style. They evaluate every draft against the same checklist below, so reviews are comparable and the pattern is teachable.
5. **Author owns revisions.** The original chapter subagent is re-dispatched with its own draft + the incoming review; it rewrites its own file and a short `revisions/<chapter>-revision-notes.md`.

**Round-robin assignment** (this project):

| Author (draft) | Reviewer (fresh instance) | Review output |
| --- | --- | --- |
| Imports subagent | Exports subagent | `reviews/review-of-imports.md` |
| Exports subagent | Hungary subagent | `reviews/review-of-exports.md` |
| Hungary subagent | Imports subagent | `reviews/review-of-hungary.md` |

`requirements-output.md` is **not** peer-reviewed — it is short, deterministic, and reviewed by the lead at T7.

**Rubric** — use verbatim in every reviewer brief. The reviewer answers each item per slide and emits a finding when an item fails:

1. Per-capita rule applied to every ranking and benchmark? (§7.1)
2. SITC scope respected — only `32`, `33`, `34`, `35` (with optional drill-downs)? (§7.2)
3. All four SITC categories iterated, in spec order? (§8.5)
4. Charting conventions followed — Vue + Chart.js, top-N sorted descending, units shown? (§7.4, §8.5)
5. Aggregate reporters (`EU27_2020`, `EU28`, `EXT_EU27_2020`) excluded from individual-country rankings? (§8.5)
6. `insufficient data` fallback used correctly when fewer than 2 non-zero reporters exist? (§8.5)
7. Slide schema fields populated (`id`, `layout`, `title`, `subtitle`, `body`, `agent_notes`)? (§8.1)
8. Anything missing vs. the chapter intro template or category template? (§8.5)

**Finding format** — every finding in a `reviews/review-of-<peer>.md` file uses this structure:

```
### <slide-id>  [BLOCKER | NIT | QUESTION]
<one-paragraph description, citing the relevant spec section>
Suggested fix: <one-line concrete change>
```

- `BLOCKER` — spec violation that must be fixed before T7. Author MUST `apply` it in the revision.
- `NIT` — quality improvement. Author MAY `apply` or `decline: <reason>`.
- `QUESTION` — clarification request. Author SHOULD `answer: <answer>` in revision notes.

**Revision contract** — in `revisions/<chapter>-revision-notes.md`, the author lists every finding by `<slide-id>` followed by exactly one of: `applied`, `declined: <reason>`, `answered: <answer>`. The lead refuses to start T7 if any `BLOCKER` is `declined` or missing.

---

## 6. Phase 1 specification

### 6.1 Global conventions

- Working directory is the repo root. All relative paths below are relative to it.
- Raw data lives under `data/`. Never commit files from `data/`.
- Prefer idempotent operations: re-running a task must not corrupt prior results.
- Read referenced source material before generating content that depends on it.

### 6.2 `download_data.sh` reference

Usage:

```bash
./download_data.sh <year>
```

- `<year>` is a 4-digit year.
- Downloads all 12 monthly `.7z` archives for that year into `data/comext_raw_<year>/`.
- Uses `wget -c` (resumable), so re-running is safe.

### 6.3 Population download (T1.POP)

The population subagent must:

- Source Eurostat population data (e.g., `demo_pjan` or `tps00001`) covering every EU-27 reporter country used in Phase 2, for years 2021–2025.
- Write results to `data/eu_population.csv`.
- Required columns, in this order: `country_code` (2-letter ISO / Eurostat reporter code, matching `REPORTER` values in Phase 2), `country_name`, `year`, `population`.
- One row per `(country_code, year)` pair. Do not include EU aggregate rows (`EU27_2020`, `EU28`, etc.).
- Idempotent: if `data/eu_population.csv` already exists and is well-formed, skip the download.

### 6.4 Filename normalization (T2)

Downloaded filenames are URL-encoded. Example:

```
files?file=comext%2FCOMEXT_DATA%2FPRODUCTS%2Ffull_v2_202412.7z
```

Apply these transformations, in order, to every file under `data/` recursively:

1. **Strip the URL prefix.** Remove the leading literal `files?file=comext%2F`.
   - `files?file=comext%2FCOMEXT_DATA%2FPRODUCTS%2Ffull_v2_202412.7z`
   - → `COMEXT_DATA%2FPRODUCTS%2Ffull_v2_202412.7z`
2. **Decode path separators.** Replace every remaining `%2F` with `_`.
   - → `COMEXT_DATA_PRODUCTS_full_v2_202412.7z`

Rules:

- Only rename files whose names still contain `files?file=comext%2F` or `%2F`. Skip already-normalized files.
- If a rename would overwrite an existing file, skip it and report a warning.

### 6.5 Archive extraction (T3)

For each folder under `data/` recursively:

1. Extract every `.7z` file in that folder into the same folder with `7z x -y`.
2. Once all `.7z` files in a folder have been extracted successfully, delete the `.7z` files and notify the user.
3. If any `.7z` in a folder fails, do not delete the `.7z` files in that folder. Report the failure and continue with other folders.

### 6.6 Phase 1 summary (T4)

Print a short summary:

- Years downloaded successfully or failed.
- Population CSV status (downloaded, skipped-existing, or failed).
- Folders fully unpacked and cleaned.
- Folders with remaining `.7z` files, with reason.

---

## 7. Domain constraints (applies to all Phase 2 outputs)

### 7.1 Per-capita analysis is mandatory

All analytical metrics in the deck — rankings, callouts, trends, and EU-27 benchmarks —
must be computed on a per-capita basis. Raw `VALUE_EUR` or `QUANTITY_KG` aggregates must
never be the primary ranking metric in any slide.

- Source of population data: `data/eu_population.csv` (produced by T1.POP). Join on `country_code = REPORTER` and `year = substr(PERIOD, 1, 4)`.
- Per-capita formula: for any aggregate `X` over a `(REPORTER, year)` pair, report `X / population(REPORTER, year)`. Use `EUR per capita` or `kg per capita` as units.
- For multi-year aggregates, divide each year's aggregate by that year's population before summing or averaging.
- Include a dedicated slide immediately after the dataset-description slide presenting each country with its population.

### 7.2 SITC scope — energy and hydrocarbons only

Restrict every analytical step (filtering, aggregation, charting) to these SITC categories:

| Code | Label |
| --- | --- |
| `32` | Coal, coke and briquettes |
| `33` | Petroleum, petroleum products and related materials |
| `34` | Gas, natural and manufactured |
| `35` | Electric current |

Optional drill-down subcategories: `333` (Crude oil), `334` (Refined petroleum products), `343` (Natural gas).

`PRODUCT_SITC` may be 3–5 digits, so apply as a prefix match, e.g. `PRODUCT_SITC LIKE '32%'`.

If the source uses a different classification, first map it to the closest SITC code and note the mapping in the slide's `agent_notes`.

### 7.3 Analytical questions to cover

Cover the following in the report chapters.

**A. Core logic & threshold queries**

- **Q1 — Coal import decreases ≥5%**: `FLOW = 'I'`, coal SITC categories, sum `VALUE_EUR` by `REPORTER` and `PERIOD`; identify reporters where `(V_t − V_{t−1}) / V_{t−1} ≤ −0.05`.
- **Q2 — Electric energy import increases ≥5%**: `FLOW = 'I'`, SITC `351`; count unique reporters where `(V_t − V_{t−1}) / V_{t−1} ≥ 0.05`.

**B. Import analysis (`FLOW = 'I'`)** — top products; partner reliance; value-vs-mass correlation; MoM growth; price volatility by `PRODUCT_SECTION`; exclusive sourcing; BEC classification averages; quantity anomalies; CPA distribution; market-share shifts.

**C. Export analysis (`FLOW = 'E'`)** — export engines; declining partners; `VALUE_NAC` vs `VALUE_EUR` ratio; `STAT_PROCEDURE` usage; raw vs finished goods; seasonality; diversity index; mass analysis; super-partners; data granularity ("Unknown" codes).

**D. Hungary analysis (`REPORTER = 'HU'`)** — trade balance; top energy partners; fastest-growing `PRODUCT_NC`; benchmark vs regional average; intermediate-goods share; procedure types; partner value per shipment; single-source dependency risk; manufacturing volume; NAC/EUR variance.

### 7.4 Charting library

Use **Vue and Chart.js only**. No other charting library.

Use the default Chart.js

---

## 8. Phase 2 specification

### 8.1 Slidev configuration

Important: follow exactly the configuration below for Slidev presentation generation

```{yaml}
theme: default
class: text-slate-900
highlighter: shiki
lineNumbers: true
transition: slide-left
mdc: true
aspectRatio: 16/9
canvasWidth: 980
colorSchema: light
```

### 8.2 Slide schema

All slides follow the same schema:

| Field | Purpose |
| --- | --- |
| `id` | Stable slide identifier. Not rendered. |
| `layout` | Slidev layout name. |
| `title` / `subtitle` / `body` | Literal content unless prefixed with `GENERATE:`. |
| `styling` | Visual directives (classes, icons, opacity, spacing). |
| `agent_notes` | Instructions for the agent only. Never rendered. |

Rules:

- Process slides top-to-bottom. Never reorder them.
- `GENERATE:` means the agent must author text using the description that follows plus any referenced files.
- Icons follow [Iconify](https://icon-sets.iconify.design/) `set:name` convention (e.g. `mdi:target-arrow`).
- `X% opacity` applies to the element itself, not its container.

### 8.3 Output folder (T5)

Write all generated files under:

```
./reports/comext-analysis-v--<YYYYMMDD>-<HHMM>/
```

Timestamp is local generation time, 24-hour clock, no seconds. Example: `./reports/comext-analysis-v--20260421-1430/`.

### 8.4 Required files in the output folder

- `requirements-output.md` — T6.REQ output; deck scaffold + Slides 1–5.
- `imports-output.md` — T6.IMP draft, then revised in place by T6.6.IMP; full Imports chapter.
- `exports-output.md` — T6.EXP draft, then revised in place by T6.6.EXP; full Exports chapter.
- `hungary-output.md` — T6.HUN draft, then revised in place by T6.6.HUN; full Hungary chapter.
- `reviews/review-of-imports.md` — T6.5.IMP output; peer review by Exports subagent.
- `reviews/review-of-exports.md` — T6.5.EXP output; peer review by Hungary subagent.
- `reviews/review-of-hungary.md` — T6.5.HUN output; peer review by Imports subagent.
- `revisions/imports-revision-notes.md` — T6.6.IMP audit trail; one line per finding with `applied` / `declined: <reason>` / `answered: <answer>`.
- `revisions/exports-revision-notes.md` — T6.6.EXP audit trail.
- `revisions/hungary-revision-notes.md` — T6.6.HUN audit trail.
- `slides.md` — assembled by the lead in T7, concatenating the **revised** chapter drafts in this order: requirements, imports, exports, Hungary.
- `package.json` — must list `@slidev/cli` and `slidev-theme-neversink` as dependencies, plus `dev`, `build`, `export` scripts.
- Any assets referenced by the deck.

### 8.4 Requirements subagent (T6.REQ) — `requirements-output.md`

The requirements subagent writes the shared deck scaffold and Slides 1–5 only. It must not write Imports, Exports, or Hungary chapters.

Sources: `docs/comext_investigation.md` and `data/eu_population.csv`.

#### Slide 1 — Cover

- **id**: `cover`
- **layout**: two-column, column gap `gap-16`
- **left column**:
  - **title** (GENERATE): concise deck title derived from the dataset and investigation in `docs/comext_investigation.md`
  - **subtitle** (GENERATE): one-line subtitle stating scope and years
- **right column**: a single chart/graph icon (e.g. `mdi:chart-line`, `mdi:chart-bar`, `mdi:chart-areaspline`), centered, 5% opacity
- **agent_notes**: ground title and subtitle in dataset `ext_go_detail` from COMEXT.

#### Slide 2 — Describe the data

- **id**: `describe-the-data`
- **layout**: centered
- **title** (GENERATE): short title introducing the dataset
- **subtitle** (GENERATE): one or two sentences mentioning all of:
  1. dataset — Eurostat COMEXT, `ext_go_detail`
  2. obtained via the source API
  3. download and unzipping were AI-assisted and executed in parallel using subagents, one per year
- **agent_notes**: tone light but direct; source of truth `docs/comext_investigation.md`.

#### Slide 3 — Population context

- **id**: `population-context`
- **layout**: centered
- **title** (GENERATE): short title introducing the population context
- **subtitle** (GENERATE): one sentence explaining per-capita interpretation
- **body**: structured table listing each country analyzed alongside its population, sourced from `data/eu_population.csv`
- **agent_notes**: fulfills per-capita requirement from Section 7.1; place immediately after dataset-description slide.

#### Slide 4 — Data quality snapshot

- **id**: `data-quality-aspects`
- **layout**: centered
- **title** (GENERATE): short title
- **subtitle** (GENERATE): one sentence summarizing shape (e.g. "X million rows across N columns, covering 2021–2025.")
- **body**: compact summary table computed from data after applying SITC scope filter (Section 7.2)

  | Aspect | Value |
  | --- | --- |
  | Total rows | `<computed>` |
  | Columns | `<count>` (`REPORTER`, `PARTNER`, `PRODUCT_SITC`, `FLOW`, `PERIOD`, `VALUE_EUR`, `QUANTITY_KG`, ...) |
  | Year coverage | `2021 – 2025` |
  | Distinct reporters | `<count>` |
  | Distinct products (`PRODUCT_SITC`) | `<count>` |
  | Missing `VALUE_EUR` | `<pct>%` |
  | Missing `QUANTITY_KG` | `<pct>%` |

- **agent_notes**: at-a-glance only; don't profile every column.

#### Slide 5 — Roadmap

- **id**: `describe-the-analysis`
- **layout**: centered
- **title** (GENERATE): short title introducing analysis structure
- **subtitle** (GENERATE): one sentence stating three chapters — imports, exports, Hungary deep-dive with YoY trends
- **agent_notes**: roadmap only; do not render chapter contents.

### 8.5 Chapter subagents (T6.IMP / T6.EXP / T6.HUN)

All three chapter subagents share the same data access contract, metrics, charting
conventions, and category iteration order.

#### Data access contract

- **Source CSVs**: `data/comext_raw_<year>/*.csv` for 2021–2025.
- **Column reference**: `docs/comext_investigation.md`.
- Columns used: `REPORTER`, `PARTNER`, `PRODUCT_SITC`, `FLOW` (`1` = import, `2` = export), `PERIOD` (`YYYYMM`), `VALUE_EUR`, `QUANTITY_KG`.
- **SITC filter**: `PRODUCT_SITC` begins with `32`, `33`, `34`, or `35`.
- **Time window**: aggregate across all months in 2021–2025 unless stated otherwise.
- **Aggregate reporters**: drop `EU27_2020`, `EU28`, `EXT_EU27_2020` from individual-country rankings; keep only for EU benchmarks.

#### Metric definitions (per-capita — Section 7.1)

Divide each year's aggregate by that year's population from `data/eu_population.csv` before summing or averaging across years.

- **Imports by country**: per-capita `sum(VALUE_EUR)` where `FLOW = 1`, grouped by `REPORTER`, filtered to the current SITC category.
- **Exports by country**: per-capita `sum(VALUE_EUR)` where `FLOW = 2`, grouped by `REPORTER`, filtered to the current SITC category.
- **Highest importer/exporter**: `REPORTER` with largest per-capita aggregate for the flow and SITC category.
- **Lowest importer/exporter**: `REPORTER` with smallest strictly positive per-capita aggregate; if fewer than 2 reporters have non-zero data, note this in `agent_notes` and render `insufficient data`.
- **EU-27 average**: per-year mean of per-capita per-country aggregates across EU reporters, excluding aggregate reporter codes.
- If a `REPORTER` is missing from `data/eu_population.csv` for a given year, exclude that `(REPORTER, year)` pair from rankings and benchmarks and note it in `agent_notes`.

#### Charting conventions

- Vue + Chart.js only, `brewer.Paired12` colorscheme when available.
- Top-N ranking: horizontal bar chart, sorted descending.
- Multi-year trend: line chart, x-axis 2021–2025, one line per series.
- Always show units (`EUR per capita`, `€ per capita`) and format large numbers with thousands separators.
- Country labels: 2-letter ISO code + full English name where space allows.

#### SITC categories iterated (in this order)

| Code | Label |
| --- | --- |
| `32` | Coal, coke and briquettes |
| `33` | Petroleum, petroleum products and related materials |
| `34` | Gas, natural and manufactured |
| `35` | Electric current |

#### Template — category ranking (Imports / Exports subagents)

- **id**: `<chapter>-<sitc>` (e.g. `imports-33`, `exports-34`)
- **layout**: title + chart + callouts (chart on top, callouts beneath)
- **title** (GENERATE): `"<Imports|Exports> — SITC <code> · <label>"`
- **subtitle** (GENERATE): `"Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR"`
- **body**:
  - **Chart**: horizontal bar, top 5 reporters by per-capita flow metric for current SITC
  - **Callouts**:
    - **Highest** `<flow>` — country code, full name, total per-capita `VALUE_EUR`
    - **Lowest** `<flow>` — country code, full name, total per-capita `VALUE_EUR`, or `insufficient data`
- **styling**: chart full width at ~60% slide height; callouts equal width with `gap-8`
- **agent_notes**: data from `data/comext_raw_2021..2025/*.csv` filtered to `PRODUCT_SITC LIKE '<code>%'`; if fewer than 5 reporters have non-zero data, render what is available and note the count in the subtitle.

#### Template — Hungary trend (Hungary subagent)

- **id**: `hungary-<sitc>`
- **layout**: title + single chart + commentary
- **title** (GENERATE): `"Hungary — SITC <code> · <label>"`
- **subtitle** (GENERATE): `"Imports vs. exports, 2021–2025, with EU-27 average (per-capita)"`
- **body**:
  - **Chart**: multi-series line, one point per year:
    - Series 1 — `HU imports`: yearly per-capita `sum(VALUE_EUR)` where `REPORTER = 'HU' AND FLOW = 1`
    - Series 2 — `HU exports`: yearly per-capita `sum(VALUE_EUR)` where `REPORTER = 'HU' AND FLOW = 2`
    - Series 3 — `EU-27 avg imports`: yearly per-capita mean across EU reporters, `FLOW = 1`
    - Series 4 — `EU-27 avg exports`: yearly per-capita mean across EU reporters, `FLOW = 2`
  - **Commentary** (GENERATE): 2–3 short bullets on the most salient trend (direction, outlier years, above/below EU average).
- **styling**: Hungary lines solid, EU-average lines dashed; one color for imports, another for exports.
- **agent_notes**: if a year is missing for Hungary, render a gap; if the category has no Hungarian trade, replace the chart with one line of commentary and keep the slide for structural consistency.

#### Chapter intro slides

Each chapter subagent starts its file with a centered section-divider slide:

- **T6.IMP** — `id: chapter-imports`, title `Chapter 1 — Imports`, subtitle (GENERATE): one sentence on top-5 EU importers per SITC energy category with highest/lowest callouts.
- **T6.EXP** — `id: chapter-exports`, title `Chapter 2 — Exports`, subtitle (GENERATE): same framing for exports.
- **T6.HUN** — `id: chapter-hungary`, title `Chapter 3 — Hungary`, subtitle (GENERATE): one sentence on Hungary's yearly imports/exports per SITC energy category with EU-27 benchmarks.

Each chapter subagent must emit only its own intro + category slides. No cross-chapter content.

### 8.6 Icon set installation

Slidev consumes Iconify icon sets as npm packages:

```bash
npm install @iconify-json/<icon-set-name>
```

Install `@iconify-json/mdi` because most icons in this spec use the `mdi:` prefix.

### 8.7 Preview start (T8)

From the newly created presentation folder, without asking for confirmation:

1. `npm install`
2. `npm run dev`

Launch the preview in the background so the user can open it in a browser.

### 8.8 Port conflict handling

Slidev serves on port `3030`. If busy (likely from a prior preview):

```bash
pkill -f slidev
```

Retry `npm run dev` once after killing the old process.

### 8.9 Phase 2 summary (T9)

At the end of report generation, summarize:

- Which report-writing subagents succeeded.
- Peer-review outcomes per chapter: number of `BLOCKER` / `NIT` / `QUESTION` findings, and how many were `applied` vs. `declined`.
- Which output documents were generated, including review and revision files under `reviews/` and `revisions/`.
- Where the final Slidev deck was written.
- Whether the preview server started successfully.

---

## 9. Source-of-truth index

- **Agent team playbook**: this file (`AGENTS.md`).
- **Dataset investigation** (column reference, dataset description): `docs/comext_investigation.md`.
- **COMEXT download script**: `download_data.sh`.
- **Filename-fix script** (if used alongside the normalization subagent): `fix_file_names.sh`.
- **Raw data** (gitignored): `data/`.
- **Population data**: `data/eu_population.csv` (produced by T1.POP).
- **Generated reports**: `reports/comext-analysis-v--<YYYYMMDD>-<HHMM>/`.

---

## 10. Agent cross review

This section is a narrative walkthrough of the peer review pattern in action. It complements the formal spec in §5.7 and the task-level details in §2 / §4. Read it if you want to understand *what actually happens between subagents* during Wave B2 and Wave B3.

### 10.1 What "cross review" means here

Cross review is a coordination pattern where members of the team review *each other's* work — in parallel, against a shared rubric — before the work is finalized. It is the agent-team analog of academic peer review or code review. In this project it sits between draft writing (Wave B1) and final assembly (T7), and it operates only on the three analytical chapters: imports, exports, and Hungary.

The requirements chapter is intentionally *not* peer-reviewed; it is short, deterministic, and reviewed by the lead at T7.

### 10.2 The two new waves at a glance

```
Wave B1 (drafts)        →  Wave B2 (reviews)              →  Wave B3 (revisions)            →  T7 (assemble)
T6.IMP T6.EXP T6.HUN       T6.5.IMP T6.5.EXP T6.5.HUN        T6.6.IMP T6.6.EXP T6.6.HUN
```

Each wave is a parallel dispatch followed by a barrier. The lead never lets the next wave start until every artifact in the current wave is on disk and well-formed.

### 10.3 Round-robin assignment

Each chapter is reviewed by exactly one peer, and each peer reviews exactly one chapter:

| Draft author | Reviewer (fresh instance) | Output file |
| --- | --- | --- |
| Imports subagent | Exports subagent | `reviews/review-of-imports.md` |
| Exports subagent | Hungary subagent | `reviews/review-of-exports.md` |
| Hungary subagent | Imports subagent | `reviews/review-of-hungary.md` |

The reviewer is always a *fresh* instance of a sibling chapter subagent — not the same context that wrote the draft, and not the lead. That is what makes it peer review rather than self-review or gatekeeping.

### 10.4 The review step (Wave B2)

For each draft, the lead dispatches a reviewer with this brief:

- **Role**: "You are a peer reviewer for `<chapter>-output.md`. You share the same role and spec as its author, but with fresh context."
- **Inputs**: the peer's draft file + §7 (domain constraints) + §8.5 (chapter spec) + the rubric in §5.7.
- **Output**: exactly one file, `reviews/review-of-<peer>.md`.
- **Constraints**: do not edit the peer's draft. Do not write any other file. Do not start `npm`.

The reviewer walks through the rubric (§5.7), produces one finding per issue, and tags each finding with a severity:

- `BLOCKER` — spec violation. Must be fixed before T7.
- `NIT` — quality improvement. Author may decline with a reason.
- `QUESTION` — clarification request. Author should respond in revision notes.

Every finding cites the slide ID it applies to and proposes a concrete fix. The reviewer does not just say "wrong" — it explains *what* spec section is violated and *how* to fix it.

### 10.5 The revision step (Wave B3)

Once all three reviews are on disk and pass schema check, the lead re-dispatches the original chapter authors with this brief:

- **Role**: "You are <Imports|Exports|Hungary> subagent. Apply peer review feedback to your own chapter."
- **Inputs**: your previous draft + your incoming `reviews/review-of-<self>.md`.
- **Output**: revised `<chapter>-output.md` (overwrite in place) + `revisions/<chapter>-revision-notes.md`.
- **Contract**: every `BLOCKER` must be `applied` in the revised draft. Every `NIT` must be `applied` or `declined: <reason>`. Every `QUESTION` must be `answered: <answer>` or marked not actionable.

The revision notes file is short — typically one line per finding — but it is the audit trail that lets the lead (and any later reader) see what changed and why.

Example `revisions/imports-revision-notes.md`:

```
imports-33: applied — recomputed per-capita using data/eu_population.csv; rerankings updated
imports-34: applied — excluded EU27_2020 from ranking
imports-35: declined — reviewer suggested adding 2020 baseline; out of scope (window is 2021–2025)
imports-32: answered — yes, "insufficient data" callout is intentional, only LU has non-zero coal data
```

### 10.6 What the lead does during cross review

Three responsibilities, all schema-level:

1. **Barrier enforcement**: don't dispatch Wave B2 until all Wave B1 drafts are on disk and non-empty. Don't dispatch Wave B3 until all reviews are on disk and use the rubric. Don't start T7 until all revisions are on disk and every `BLOCKER` is `applied`.
2. **Schema checks, not content judgment**: the lead verifies that review files use the rubric and that revision notes account for every finding. The lead does *not* second-guess whether a `BLOCKER` is "really" a blocker — that is the reviewer's call. The lead does not rewrite reviews.
3. **Escalation**: if a `BLOCKER` is `declined` or missing in a revision, redispatch the author once with the specific blocker quoted. If still unresolved, halt and surface the discrepancy to the user.

The lead's content review at T7 is unchanged. Cross review supplements it with peer-level scrutiny; it does not replace lead-level scrutiny.

### 10.7 Worked example

Suppose the Imports subagent ranks countries by raw `VALUE_EUR` for SITC 33, forgetting the per-capita rule in §7.1.

1. **Wave B1**: Imports subagent writes `imports-output.md`. Slide `imports-33` shows Germany, Italy, France at the top.
2. **Wave B2**: a fresh Exports subagent (acting as reviewer) reads the draft, walks the rubric, and writes:

   ```
   ### imports-33  [BLOCKER]
   Ranking is by raw VALUE_EUR. §7.1 mandates per-capita for every
   ranking and benchmark.
   Suggested fix: divide each REPORTER's yearly sum by population
   from data/eu_population.csv before ranking. Expect Luxembourg,
   Netherlands, Belgium to move up.
   ```
3. **Wave B3**: Imports subagent re-runs, recomputes per-capita, overwrites `imports-output.md`, and writes `revisions/imports-revision-notes.md` with `imports-33: applied — recomputed per-capita`.
4. **T7**: lead concatenates the *revised* `imports-output.md` (along with the other revised chapters and the requirements chapter) into `slides.md`.

The bug is caught by a peer, fixed by the original author, and the entire exchange is on disk in two named files. A reader of the showcase can open them after the run and see exactly what one subagent told another and what changed in response.

### 10.8 What this teaches (showcase value)

Cross review demonstrates three things the default star-topology flow cannot:

1. **Peers can be reviewers.** Specialization is not only useful at write time — the same role can be redeployed against a peer's output without context-switching to "lead" mode.
2. **P2P collaboration in agent teams is wave-shaped.** "Agents talking to each other" does not mean a chat channel; it means another fan-out + barrier with new artifacts.
3. **Quality has a tunable cost.** This project uses the lightweight variant (one reviewer per author, one revision pass). Stricter variants (two reviewers, mandatory revisions, consensus reconciliation) cost more and catch more.

### 10.9 Cost

- **Wall-clock**: roughly +30–40% of Phase 2's baseline duration. Wave B2 and Wave B3 each take about as long as the slowest single chapter took in Wave B1.
- **Token cost**: ~+50% of Phase 2's baseline. Each chapter is read once more (by its reviewer) and rewritten partially (by the author).
- **Spec complexity**: one new subsection (§5.7) plus this narrative section. The hard gates and dependency graph each get a few extra entries; nothing else in §§1–4 changes shape.
