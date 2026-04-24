# Claude Code Agent Teams Showcase

A worked example of running a non-trivial analysis workflow as a **Claude Code agent team** — one lead orchestrator fanning work out to specialized subagents, plus a peer-review round where subagents critique each other's output.

The analysis itself (EU energy trade via Eurostat COMEXT, rendered as a Slidev deck) is just the vehicle. The point of this repo is to show *how* to structure, dispatch, and gate an agent team end-to-end.

## What's in here

- [`CLAUDE.md`](./CLAUDE.md) — the agent team playbook. This is the single source of truth for agent execution: team topology, task registry, dependency graph, execution playbook, peer-review pattern, and the domain spec the subagents follow.
- [`download_data.sh`](./download_data.sh), [`fix_file_names.sh`](./fix_file_names.sh) — Phase 1 helper scripts used by the data-acquisition subagents.
- `docs/` — dataset reference material (`comext_investigation.md`) read by the report-writing subagents.
- `scripts/` — supporting scripts.
- `data/` (gitignored) — raw COMEXT archives and the derived `eu_population.csv`, produced by Phase 1.
- `reports/comext-analysis-v--<YYYYMMDD>-<HHMM>/` — timestamped outputs of a run: chapter drafts, peer reviews, revision notes, and the assembled `slides.md` Slidev deck.

## The patterns this showcases

### 1. Single-lead, star-shaped team

One lead orchestrator plans, dispatches, reviews, and reports. Subagents never talk to each other directly — every handoff goes through the lead or through a file on disk. Every subagent owns exactly one deliverable, and exactly one subagent writes each output file (single-writer rule).

Concretely in this repo:

| Role | Count | Deliverable |
| --- | --- | --- |
| Lead orchestrator | 1 | Plans, dispatches, reviews, assembles `slides.md`. |
| Year-download subagent | 5 (parallel) | Raw COMEXT archives for one year. |
| Population subagent | 1 (parallel) | `data/eu_population.csv`. |
| Normalization / Unpack subagents | 1 each | Renamed and extracted files in `data/`. |
| Requirements subagent | 1 | `requirements-output.md` (deck scaffold + Slides 1–5). |
| Imports / Exports / Hungary subagents | 1 each (parallel) | Their own chapter file. |
| Preview subagent | 1 | Local Slidev dev server. |

### 2. Wave-based parallel dispatch with hard barriers

Work is broken into waves; within a wave, independent subagents run concurrently, and the lead refuses to start the next wave until every artifact in the current wave is on disk and well-formed:

- **Wave A** — 6 subagents in parallel download five years of COMEXT data plus the EU population CSV.
- **Wave B1 (drafts)** — 4 subagents in parallel write the deck scaffold and the three analytical chapters.
- **Wave B2 (peer reviews)** — 3 subagents in parallel review each other's drafts.
- **Wave B3 (revisions)** — 3 subagents in parallel apply the peer feedback to their own chapters.
- **T7 / T8** — the lead assembles `slides.md` and starts the preview.

See [`CLAUDE.md`](./CLAUDE.md) §2–§4 for the full task registry, dependency graph, and execution playbook.

### 3. Agent cross review (peer review between subagents)

The flagship pattern. Between the draft wave and final assembly, a *fresh* instance of a sibling chapter subagent reviews each draft against a shared rubric (per-capita rule, SITC scope, charting conventions, slide schema, etc.). Round-robin:

| Draft author | Reviewer | Output |
| --- | --- | --- |
| Imports | Exports (fresh instance) | `reviews/review-of-imports.md` |
| Exports | Hungary (fresh instance) | `reviews/review-of-exports.md` |
| Hungary | Imports (fresh instance) | `reviews/review-of-hungary.md` |

Reviewers emit findings tagged `BLOCKER` / `NIT` / `QUESTION` with a one-line suggested fix. Authors then rewrite their own chapter and commit an audit trail in `revisions/<chapter>-revision-notes.md` with `applied` / `declined: <reason>` / `answered: <answer>` per finding. The lead refuses to start assembly if any `BLOCKER` is unaddressed.

The narrative walkthrough — including a worked example, cost analysis, and what stricter variants would look like — is in [`CLAUDE.md`](./CLAUDE.md) §5.7 and §10.

### 4. Self-contained subagent briefs

Every subagent is dispatched with a prompt that names its role, lists its exact inputs and output path, points to the specific spec sections it must follow, and spells out its non-goals (especially: don't touch peer subagents' files). Subagents never assume shared conversation history.

### 5. Idempotent, file-based handoffs

Every handoff is a file on disk. `download_data.sh` uses `wget -c`, normalization skips already-clean filenames, and revisions overwrite drafts in place — so any subagent can be retried without corrupting peer state.

## Reading order

1. [`CLAUDE.md`](./CLAUDE.md) §1 — agent team structure.
2. [`CLAUDE.md`](./CLAUDE.md) §2 and §3 — task registry and dependency graph.
3. [`CLAUDE.md`](./CLAUDE.md) §5 — generalizable agent-teams guideline (topology, decomposition rules, dispatch pattern, prompt template, failure handling, peer review).
4. [`CLAUDE.md`](./CLAUDE.md) §10 — narrative walkthrough of the cross-review pattern with a worked example.
5. Sections §6–§9 — the domain spec the subagents follow (data acquisition, SITC scope, per-capita rule, slide schema).

## Running it

The repo is meant to be driven by a Claude Code agent acting as the lead. Point the agent at [`CLAUDE.md`](./CLAUDE.md) and ask it to run the playbook; it will dispatch the subagents, execute the waves, and produce a timestamped folder under `reports/` containing the chapter drafts, peer reviews, revision notes, and the assembled Slidev deck.

Scripts are standalone too:

```bash
./download_data.sh 2024   # fetch one year of COMEXT archives
```

## What this is not

- Not a general-purpose framework — the scaffolding is intentionally hand-rolled so the patterns stay visible.
- Not a finished analysis product — the generated deck is illustrative; the interesting artifacts for a reader are the `reviews/` and `revisions/` folders, which show one subagent critiquing another and the author responding.
