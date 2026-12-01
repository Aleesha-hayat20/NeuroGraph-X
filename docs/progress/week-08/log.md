# Week 8 log

Work plan dates 16 to 22 November 2026. The week's work ran from 20 November, after Week 7
closed, to the release on 1 December; the final evaluation moved to 2 December (plan,
change of plan of 24 November).

## Entries

### 20 to 29 November (Aleesha): release preparation, the ensemble, version 1.0.0
- **Release checklist (#174):** `docs/release/checklist.md`, what must be true on `main`, in
  CI and on the demonstration machine before `v1.0-fyp1` is tagged, and the hotfix route.
- **Robustness and performance follow-ups (PR #202 review):** the API loads the model code at
  start-up, so the first analysis no longer pays about 4.5 seconds of library loading; a
  connectome with missing or infinite values answers 503 with its own sentence. Benchmark on
  the demonstration MacBook, 23 November: 72 to 78 ms median per analysis, server start-up
  2.26 s, 20 of 20 repeats identical for every atlas (`docs/reports/performance.md`).
- **`SETUP.md` rewritten (#137)** for the clean-clone test, and the findings of Alishba's
  test on Windows fixed (#177, PR #212): text files hashed with LF on every platform,
  PyYAML 6.0.3, commands that run in Windows PowerShell.
- **Memo 0017 (#206) and the ensemble script (PR #208):** the equal-weight mean of the four
  final models' probability of autism, with check, CV and measure-once modes, its own log
  and integrity check section 8. Measured once on 27 November (PR #213), ensemble
  `a7f3095e`: accuracy 0.62 (95% interval 0.52 to 0.71), balanced accuracy 0.616, AUC
  0.680, against a majority baseline of 0.54.
- **Version 1.0.0** in the package, the API and the dashboard; supervisor meetings of 17
  and 19 November logged; CHANGELOG; the week's branch merged (PR #219, 29 November).

### 23 to 25 November (Laiba): round 2 dashboard cases, API reference, ensemble endpoint
- **Manual test round 2, dashboard cases (#179, PR #207):** all 11 pass on build `08264c4`,
  so the round 1 bugs #198, #199 and #200 are confirmed fixed.
- **API reference final (#183, PR #209):** running the API without `make`, what the API does
  not serve, and `tests/test_api_docs.py`, which fails if `docs/api.md` and the served
  endpoints disagree.
- **`GET /models/ensemble` (PR #214):** the ensemble's recorded result, 404 when it has not
  been measured on the active dataset, with tests and `docs/api.md`.

### 24 to 30 November (Alishba): diagrams, round 2 API checks, clean clone, user manual
- **Final diagram set (#186, PRs #205, #210, #218, #221):** system architecture, use case,
  DFD levels 0 and 1, class diagram in standard UML notation, the run-analysis activity
  diagram, the run-analysis and regenerate sequence diagrams and the database schema, each
  with its draw.io or PlantUML source.
- **Manual test round 2, API checks (#182, PR #211):** all 14 pass on build `678e8d7`.
- **Clean-clone test (#177, PR #212):** `SETUP.md` followed alone on Windows, 24 November;
  ten findings, all fixed.
- **User manual final (#185, PRs #215, #217, #220):** linked from the README; Figure 7.1 and
  Figure 7.2 retaken on release 1.0.0.
- **Ensemble row on the Models page (PR #216):** "Ensemble of the four atlases (memo 0017)",
  hidden when the endpoint answers 404.

### 1 December (Laiba and Alishba): round 2 addendum on 1.0.0
- **Addendum (PR #222):** AC-01 repeated on version 1.0.0; AC-15, the new endpoint, checked
  by Alishba; TC-09 with the ensemble row checked by Laiba, on the real data and in fixture
  mode. All pass; no bugs filed. Final counts: pytest 480, Vitest 59, Playwright 1.
- **Supervisor meeting:** review of the final deck and the poster
  (`docs/progress/meetings.md`).

### 1 December (Aleesha): release clean-up
- The activity and run-analysis sequence diagrams state the final graph density (strongest
  5% of connections, memo 0011) instead of the baseline 10%; the sequence diagram source no
  longer marks the analysis log as planned, and neither does `db/schema.sql`.
- SRS version 1.3: the ensemble endpoint and Models row under FR-16 and FR-32, and the
  dashboard status at release. AC-15 and the ensemble step of TC-09 added to the manual
  test cases. Report Chapter 3 outline in the order of midterm jury remark 2; the remarks
  page updated. README: the FYP-I release results.
- The demonstration analyses of 23 November (`runs/analysis_log.jsonl`, four records)
  committed with the release (memo 0013, part 1).

## Decisions taken
- Memo 0017 accepted on 24 November (option 1): the ensemble is reported as one extra
  result beside the four single-atlas models, which stay the main results and the served
  models.
- The final evaluation moved to 2 December; `v1.0-fyp1` is tagged after the round 2
  addendum passes.

## Release walk-through
**1 December 2026, demonstration MacBook, branch `release/v1.0-fyp1` (`main` with PRs
#220 to #222 merged, and this clean-up).** Every check of `docs/release/checklist.md`,
Section 3, passed: ruff clean; pytest 480 passed with none skipped; the API smoke test and
the integrity check on the fixture data; the integrity check on the real data, 39 passed
and 0 failed; the CPU prediction `control:0.5124` for participant 0050011 on CC200;
`build_db.py` with 64 runs, 4 models and 4 analyses; the dashboard lint, 59 tests and the
build. The tag is placed on the merge commit of this branch once CI passes on it.

## Week close
**Planned for Sunday 22 November; closed on Tuesday 1 December.**
**Gate items:**
- `v1.0-fyp1` tagged on `main`, CI green: met.
- User manual, test reports, model cards and deck in place: met; Report v2.0 is completed
  after the evaluation (`docs/report/README.md`).
- Manual test round 2 executed, no open bug that breaks the demonstration: met.
- Demonstration rehearsed; fallback video on the laptop and a USB drive: met.

**Carried past the tag:** the user manual's remaining screenshots retaken on release 1.0.0
with its table of contents refreshed (Alishba), and Report v2.0. FYP-II follows the order of
work of memo 0015.
