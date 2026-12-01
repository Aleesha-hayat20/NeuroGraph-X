# Manual system test cases

**Purpose:** checks a person carries out through the dashboard, one per use case, so that
every FYP-I use case is shown to work end to end on the real data. Automated tests (pytest,
Vitest, Playwright) check the parts; these check the whole system as a user meets it.
**Template:** FYP-I Final Work Plan, Section 5.6. **Backlog:** W5-17 (Alishba and Aleesha).
**Rounds:** round 1 in Week 7 (results in `docs/testing/round_1.md`), round 2 in Week 8
(`round_2.md`), each run by someone who did not build the feature under test
(cross-testing).

## How to use this file

- The cases below are the **definition**: what to do and what should happen. They change
  only when a use case changes.
- Each round copies the cases it runs into `round_N.md` and fills in **Actual result**,
  **Status**, **Tester**, **Date** and **Build**. A failed case gets a bug issue on the
  board, and its number goes in the Actual result.
- **Status** is one of: `Pass`, `Fail`, `Blocked` (could not be run, for example the
  feature is not merged yet), `Not run`.
- **Build** is the short commit hash the dashboard and API were running
  (`git log --oneline -1`).
- Expected results are written for the **real ABIDE data** (1,112 participants). The same
  steps work in fixture mode (`NGX_DATA=fixtures`), where the counts are those in
  `fixtures/README.md`; a fixture run is a rehearsal, not a round result.
- Use case names follow the FYP-I use case diagram. Four cases (TC-01, TC-02, TC-03, TC-09)
  are supporting dashboard views that the diagram has no use case for; their **Use case**
  row says so. If the diagram's numbering changes, update the **Use case** row, not the
  test ID.

## Template

| Field | |
|---|---|
| **ID** | TC-NN |
| **Use case** | the use case this case demonstrates |
| **Preconditions** | what must be true before step 1 |
| **Steps** | numbered actions, one per line |
| **Expected result** | what the tester must see; numbers where there are numbers |
| **Actual result** | filled in during a round |
| **Status** | filled in during a round |
| **Tester** | filled in during a round |
| **Date** | filled in during a round |
| **Build** | filled in during a round |

Common preconditions for every case: the API is running on the real data
(`make api`, `/health` shows `"data_mode": "real"`), the dashboard is open in a browser,
and the page shows the research-use notice.

---

## TC-01 Cohort overview

| Field | |
|---|---|
| **ID** | TC-01 |
| **Use case** | Supporting view: cohort overview (no use case in the diagram) |
| **Preconditions** | Common preconditions; the Overview page is merged (W7-16) |
| **Steps** | 1. Open the Overview page. 2. Read the totals. 3. Read the quality-gate counts. 4. Look at the charts. |
| **Expected result** | 1,112 participants: 861 included, 251 excluded by quality control. Excluded by first gate: rater 241, motion 10, completeness 0. Included by split: 100 frozen, 761 development. The charts by group (autism 396 included and 143 excluded, control 465 and 108) and by site (20 sites) agree with these totals. Same numbers as `GET /cohort/summary`. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-02 Browse and filter participants

| Field | |
|---|---|
| **ID** | TC-02 |
| **Use case** | Select participant (supporting view: browse and filter) |
| **Preconditions** | Common preconditions |
| **Steps** | 1. Open Participants. 2. Filter site = NYU. 3. Add quality status = included. 4. Add group = autism. 5. Clear all filters. |
| **Expected result** | Step 2: 184 NYU participants. Step 3: 172. Step 4: 74. Step 5: all 1,112 again. The header totals (1,112 / 861 / 251) do not change while filtering. Each row shows a quality badge. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-03 Excluded participant cannot be analysed

| Field | |
|---|---|
| **ID** | TC-03 |
| **Use case** | Select participant (an excluded participant) |
| **Preconditions** | Common preconditions |
| **Steps** | 1. Open Participants. 2. Find participant 0050002 (PITT) in the table. |
| **Expected result** | Quality badge "excluded", with the reasons "qc_rater_1 = fail", "qc_func_rater_2 = fail", "qc_func_rater_3 = fail". The Run button is disabled and its reason is shown. No analysis is created: History shows no new record (check this once the History page is merged). |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-04 Run an analysis

| Field | |
|---|---|
| **ID** | TC-04 |
| **Use case** | Run analysis |
| **Preconditions** | Common preconditions; a model is registered for CC200 (`GET /atlases`) |
| **Steps** | 1. In Participants, press Run on participant 0050011 (frozen set). 2. On the Analysis page, check the four atlases are offered. 3. Choose CC200. 4. Run. |
| **Expected result** | Four atlases listed, each showing its number of regions and whether a model is registered. The result shows the prediction (autism or control), the confidence as a percentage from 50 to 100 under the label "Confidence in this prediction", a badge "calibrated" or "not calibrated" that matches the calibrated flag, the atlas, the model's run ID and a new 12-character analysis ID, with the research-use notice. No development-pool note appears, because 0050011 is in the frozen evaluation set. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-04b Development-pool note

| Field | |
|---|---|
| **ID** | TC-04b |
| **Use case** | Run analysis (development-pool participant) |
| **Preconditions** | TC-04 passed; the development-pool note is merged (memo 0013) |
| **Steps** | 1. Pick any retained participant from `data/splits/cv5_folds.csv` (the development pool) and write the ID in the Actual result. 2. In Participants, press Run on that participant. 3. Choose CC200. 4. Run. |
| **Expected result** | The result is shown as in TC-04, with a note that the participant is in the development pool: the final models were trained on all 761 development participants, so the prediction is not an independent test (memo 0013). |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-05 Same participant on a second atlas

| Field | |
|---|---|
| **ID** | TC-05 |
| **Use case** | Run analysis (another atlas) |
| **Preconditions** | TC-04 passed; a model is registered for a second atlas |
| **Steps** | 1. Keep participant 0050011. 2. Choose a second atlas with a registered model. 3. Run. 4. Look at an atlas that has no registered model, if one exists. |
| **Expected result** | A second result with a different analysis ID and that atlas's run ID. An atlas without a registered model cannot be chosen: its option is disabled with the note "no model registered", and no analysis is created. A direct request to the API for such an atlas returns 503 "No model is registered for atlas '...'." If every atlas has a model at test time, run step 4 in fixture mode, where Harvard-Oxford has data but no model. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-06 Analysis history

| Field | |
|---|---|
| **ID** | TC-06 |
| **Use case** | View run history |
| **Preconditions** | TC-04 and TC-05 passed; the History page is merged (W6-12) |
| **Steps** | 1. Open History. 2. Filter by participant 0050011. 3. Filter by atlas CC200. 4. Open one record. |
| **Expected result** | Both analyses listed, newest first. Step 3 leaves only the CC200 analysis. Step 4 shows all ten fields of the record, the same as `GET /analyses/{analysis_id}`. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-07 Regenerate a past analysis

| Field | |
|---|---|
| **ID** | TC-07 |
| **Use case** | Regenerate past result |
| **Preconditions** | TC-06 passed; regenerate is merged (backlog W6-06, W7-17) |
| **Steps** | 1. In History, open the CC200 analysis of 0050011. 2. Press Regenerate. |
| **Expected result** | A new record appears, pointing to the original (`reproduces_analysis_id`), with the same run ID. The dashboard shows the result is identical: same prediction, same confidence to 4 decimals, same calibrated flag. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-08 Export an analysis record

| Field | |
|---|---|
| **ID** | TC-08 |
| **Use case** | Export report |
| **Preconditions** | TC-06 passed; export is merged (backlog W6-07) |
| **Steps** | 1. Open one analysis. 2. Export as JSON. 3. Export as CSV. 4. Open both files. |
| **Expected result** | Files named `analysis_<id>.json` and `analysis_<id>.csv`. JSON holds the ten fields; CSV has one header row of the ten field names and one data row. Values match the record on screen. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-09 Models and calibration

| Field | |
|---|---|
| **ID** | TC-09 |
| **Use case** | Supporting view: models and calibration (no use case in the diagram) |
| **Preconditions** | Common preconditions; final models registered (backlog W6-04); the Models page is merged (W6-11) |
| **Steps** | 1. Open Models. 2. Check each atlas. 3. Open the reliability diagram of one atlas. 4. Restart the API in fixture mode and open Models again. |
| **Expected result** | All four atlases with cross-validation and frozen-set metrics, the majority-class baseline, calibration error before and after calibration, and a reliability diagram. Figures equal the registry (`GET /models`) and the model cards in `docs/model_cards/`. Below the four atlases, the row "Ensemble of the four atlases (memo 0017)" with its cross-validation and frozen-set results, equal to `GET /models/ensemble` and marked "not calibrated". In fixture mode (step 4), no ensemble row and no error message. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

## TC-10 Exclusion log

| Field | |
|---|---|
| **ID** | TC-10 |
| **Use case** | View exclusion log |
| **Preconditions** | Common preconditions; the Exclusions page is merged (W7-15) |
| **Steps** | 1. Open Exclusions. 2. Filter by gate = motion. 3. Find participant 0050039. |
| **Expected result** | 251 excluded participants, each with gate and reason. Step 2: 10 participants. Step 3: PITT, control, reason "func_mean_fd = 0.602 > 0.5". Same as `GET /exclusions` and `docs/reports/exclusion_log.csv`. |
| **Actual result** | |
| **Status** | Not run |
| **Tester** | |
| **Date** | |
| **Build** | |

---

## API checks

**Purpose:** the same use cases checked one layer down, at the REST API (memo 0013), so a
round records the API and its data flow even where a dashboard page is not merged yet, and
a dashboard failure can be placed on the right side of the interface. Each check names the
dashboard case it backs. Requests go to the API on the real data (`make api`) with `curl`
or the interactive reference at http://127.0.0.1:8000/docs. A check that would create
records (AC-06 to AC-09) adds them to the analysis log like any analysis.

| ID | Backs | Request | Expected result |
|---|---|---|---|
| AC-01 | all | `GET /health` | 200; `"status": "ok"`, `"data_mode": "real"`, `"participant_table_found": true` |
| AC-02 | TC-01 | `GET /cohort/summary` | 200; total 1112, included 861, excluded 251; excluded by gate rater 241, motion 10, completeness 0; by split frozen 100, development 761 |
| AC-03 | TC-02 | `GET /participants?site=NYU`, then with `&qc_status=included`, then with `&group=autism` | 184, 172 and 74 participants; the totals in every response stay 1112, 861 and 251 |
| AC-04 | TC-03 | `GET /participants/0050002`; `POST /analyses` with `{"participant_id": "0050002", "atlas": "cc200"}` | Excluded, gate rater, reasons `qc_rater_1 = fail`, `qc_func_rater_2 = fail`, `qc_func_rater_3 = fail`; the POST returns 409 with that gate and those reasons in `detail`, and no record is added |
| AC-05 | TC-04 | `GET /atlases` | Four atlases: aal 116, cc200 200, ho 111, dosenbach160 161 regions, each with data present and a model registered |
| AC-06 | TC-04 | `POST /analyses` with `{"participant_id": "0050011", "atlas": "cc200"}` | 201; run `cf60f29e`, prediction control, confidence 0.5124, calibrated true, a new 12-character analysis ID |
| AC-07 | TC-05 | The same participant with `ho`, `aal` and `dosenbach160` | 201 each; runs `76533df4`, `57900b0d`, `5ee28510`; predictions autism with confidence 0.6174, 0.777 and 0.6709 |
| AC-08 | TC-06 | `GET /analyses?participant_id=0050011`, then with `&atlas=cc200`; `GET /analyses/{analysis_id}` for the AC-06 record | Newest first, the AC-07 records before the AC-06 record; with the atlas filter, CC200 records only; the single record has the ten fields of memo 0013 |
| AC-09 | TC-07 | `POST /analyses/{analysis_id}/regenerate` for the AC-06 record | 201; `"identical": true`; the new record has `reproduces_analysis_id` equal to the AC-06 analysis ID and the same run ID, prediction, confidence and calibrated flag |
| AC-10 | TC-08 | `GET /analyses/{analysis_id}/export?format=json` and `?format=csv` | 200; files `analysis_<id>.json` and `analysis_<id>.csv`; the CSV has the header `analysis_id,timestamp,participant_id,atlas,run_id,prediction,confidence,calibrated,git_commit,reproduces_analysis_id` and one data row |
| AC-11 | TC-09 | `GET /models` | Four atlases with runs aal `57900b0d`, cc200 `cf60f29e`, ho `76533df4`, dosenbach160 `5ee28510`, each calibrated (Platt); frozen-set accuracy, balanced accuracy and AUC equal the model cards in `docs/model_cards/`, which round to three decimals |
| AC-12 | TC-10 | `GET /exclusions`, then `?gate=motion` | 251, then 10; 0050039 is PITT, control, reason `func_mean_fd = 0.602 > 0.5` |
| AC-13 | TC-04, TC-05 | `POST /analyses` with atlas `xyz`; with participant `0099999` | 422 `Unknown atlas 'xyz'. Use one of: aal, cc200, ho, dosenbach160`; 404 `Unknown participant: 0099999` |
| AC-14 | data flow | `python scripts/build_db.py`; `wc -l runs/run_log.jsonl runs/analysis_log.jsonl` | The script reports `<n> runs, 4 registered models, <m> analyses (real data)`, with n and m equal to the line counts of the two files |
| AC-15 | TC-09 | `GET /models/ensemble` on the real data; then the same request with the API in fixture mode (`make api-fixtures`) | Real data: 200; ensemble `a7f3095e` with its four members, frozen-set accuracy 0.62 (95% interval 0.522 to 0.709), balanced accuracy 0.616, AUC 0.680, and CV accuracy 0.695 ± 0.020, equal to `runs/ensemble_log.jsonl`; `GET /models` still lists four entries. Fixture mode: 404 `The ensemble has not been measured on this dataset.` |

---

## Coverage

| FYP-I demonstration step (work plan 2.1) | Case |
|---|---|
| 1 Cohort overview | TC-01 |
| 2 Participants, filters, excluded participant | TC-02, TC-03 |
| 3 Four atlases offered | TC-04 |
| 4 Run an analysis | TC-04, TC-04b |
| 5 Second atlas | TC-05 |
| 6 History | TC-06 |
| 7 Regenerate | TC-07 |
| 8 Export | TC-08 |
| 9 Models | TC-09 |
| 10 Exclusions | TC-10 |
| 11 FYP-II tabs | No manual case; the frontend test `dashboard/src/pages/PlannedPages.test.jsx` checks that both pages say they are planned for FYP-II |
