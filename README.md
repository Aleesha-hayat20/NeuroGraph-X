# NeuroGraph-X

A graph neural network platform for reliability-aware brain connectivity analysis in autism research.

Final Year Project 2026-27, Department of Computer Science, FAST-NUCES Peshawar.

| | |
|---|---|
| **Team** | Aleesha Hayat (23I-0682), Laiba Afridi (23I-6035), Alishba Fayaz (23P-0535) |
| **Supervisor** | Dr. Hafeez Anwar |
| **Dataset** | ABIDE Preprocessed, resting-state functional MRI |

## What this is

Published deep learning models for autism on the open ABIDE data report accuracies of about
70 per cent: 70 per cent for a deep neural network on 1,035 participants under 10-fold
cross-validation (Heinsfeld et al., 2018), and 70.4 per cent (AUC 0.75) for a graph
convolutional network on 871 participants, also under 10-fold cross-validation
(Parisot et al., 2018). Yet none of them is usable by a research team that did not build it.
Existing neuroimaging platforms process data but do not deploy trained models or issue
predictions, and no available tool reports how far a prediction depends on analysis
settings the user did not choose.

NeuroGraph-X turns that class of model into a working platform, and makes every prediction
it issues carry a reliability envelope.

**This is a research analysis tool. It does not diagnose, and it is not a medical device.**

References:
Heinsfeld, A. S., Franco, A. R., Craddock, R. C., Buchweitz, A., and Meneguzzi, F. (2018).
Identification of autism spectrum disorder using deep learning and the ABIDE dataset.
*NeuroImage: Clinical*, 17, 16 to 23. https://pubmed.ncbi.nlm.nih.gov/29034163/
Parisot, S., Ktena, S. I., Ferrante, E., Lee, M., Guerrero, R., Glocker, B., and Rueckert, D.
(2018). Disease prediction using graph convolutional networks: application to autism
spectrum disorder and Alzheimer's disease. *Medical Image Analysis*, 48, 117 to 130.
https://doi.org/10.1016/j.media.2018.06.001 (preprint: https://arxiv.org/abs/1806.01738)

## Who it is for

In FYP-I, researchers and reviewers explore the ABIDE cohort through the platform: every
analysis is calibrated, traceable to its trained model, reproducible and exportable. In
FYP-II the platform opens to research groups and hospital research units that hold their
own resting-state fMRI. They upload a participant's preprocessed brain-region time series;
the platform checks how far the data resemble its training data, and every result reports
how far it can be trusted on a scanner the model never saw. The direction and its order of
work are set in [memo 0015](docs/decisions/0015-real-world-repositioning.md), following the
advice of the midterm jury.

## FYP-I release: v1.0-fyp1

Four of the seven modules are complete: M1 ingestion and quality control, M2 connectome
engine, M3 model service and M7 web dashboard. M5 runs as a skeleton on the synthetic
fixture data (memo 0016); M4, M5 on real data and M6 are FYP-II work.

From the ABIDE Preprocessed cohort of 1,112 participants, 861 pass quality control
(memo 0003). A frozen evaluation set of 100 was drawn once (memo 0005); the other 761 are
the development pool for 5-fold cross-validation. One graph convolutional network is
trained per atlas, its configuration selected by a fixed rule (memo 0011), its confidence
calibrated with Platt scaling (memo 0010), and the frozen set measured once:

| Atlas | Final run | CV balanced accuracy | Frozen accuracy (95% interval) | Frozen balanced accuracy | Frozen AUC |
|---|---|---|---|---|---|
| AAL (116 regions) | `57900b0d` | 0.682 | 0.65 (0.55 to 0.74) | 0.652 | 0.666 |
| CC200 (200 regions) | `cf60f29e` | 0.678 | 0.55 (0.45 to 0.64) | 0.548 | 0.625 |
| Harvard-Oxford (111 regions) | `76533df4` | 0.670 | 0.63 (0.53 to 0.72) | 0.624 | 0.682 |
| Dosenbach 160 (161 regions) | `5ee28510` | 0.651 | 0.62 (0.52 to 0.71) | 0.618 | 0.668 |
| Ensemble of the four (memo 0017) | `a7f3095e` | 0.687 | 0.62 (0.52 to 0.71) | 0.616 | 0.680 |

Always guessing the larger group scores 0.54 on the frozen set. Cross-validation figures
are optimistic, because the configuration was selected on them; the frozen-set figures are
the ones to quote. The ensemble is reported for comparison and not served: every analysis
uses one atlas's model. Details: [final results](docs/reports/final_results.md),
[model cards](docs/model_cards/), [ensemble](docs/reports/ensemble.md),
[confound check](docs/reports/confound_check.md).

At release, 480 Python tests pass on the real data (CI runs 479 of them on the fixture
data; the performance test needs the real data), with 59 dashboard tests and one end-to-end
test. CI runs all three suites on every push (`docs/testing/`).

## Modules

| Module | Layer | Function |
|---|---|---|
| M1 Ingestion and Quality Control | Data | Retrieval, validation, quality screening, exclusion logging |
| M2 Connectome Engine | Data | Region time series to weighted graph, four atlases |
| M3 GNN Model Service | Application | Trained classifier, inference, calibrated confidence |
| M4 Explanation Module | Application | Region and connection attribution |
| M5 Reliability Module | Application | Re-runs across seed, sample, atlas and site |
| M6 Report Generator | Presentation | Exportable reports with full run configuration |
| M7 Web Dashboard | Presentation | Participant selection, results, reliability display |

## Quick start

```bash
git clone https://github.com/Aleesha-hayat20/NeuroGraph-X.git
cd NeuroGraph-X

python3 -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
pip install -e .

pytest                             # should pass before you change anything
```

[`SETUP.md`](SETUP.md) takes a fresh clone to a running dashboard, first on the synthetic
fixture dataset and then on the real ABIDE data, and lists the checks CI runs.

## Documentation

| Document | Where |
|---|---|
| Setup, from a clean clone to a running dashboard | [`SETUP.md`](SETUP.md) |
| API reference, every endpoint and error | [`docs/api.md`](docs/api.md) |
| Model cards, one per atlas | [`docs/model_cards/`](docs/model_cards/) |
| Decision memos, the reasoning behind every choice | [`docs/decisions/`](docs/decisions/) |
| Design diagrams | [`docs/design/`](docs/design/) |
| Test plan, manual test cases and round reports | [`docs/testing/`](docs/testing/) |
| Results, performance and limitation analyses | [`docs/reports/`](docs/reports/) |
| Release checklist | [`docs/release/checklist.md`](docs/release/checklist.md) |
| Weekly plans and logs, supervisor meetings | [`docs/progress/`](docs/progress/) |
| What changed, week by week | [`CHANGELOG.md`](CHANGELOG.md) |

## Week 1 workflow

```bash
python scripts/01_fetch_phenotypic.py     # download the phenotypic CSV, list its columns
python scripts/02_metadata_report.py      # build docs/reports/metadata_report.md
python scripts/03_pilot_atlas.py --n 5    # pilot one atlas, verify a correlation matrix
python scripts/04_fetch_all_atlases.py --limit 20   # optional trial on 20 participants
caffeinate -i python scripts/04_fetch_all_atlases.py  # all four atlases, everyone (macOS)
```

Run them in that order. Step 1 downloads one small CSV. Step 3 downloads region time
series for the pilot atlas only. Step 4 downloads all four atlases and writes
`docs/reports/atlas_summary.md`. It is resumable: if it stops, run it again.
`caffeinate -i` only keeps a Mac awake; on Linux or Windows drop it.

## Week 2 workflow

```bash
python scripts/05_apply_qc.py            # QC screen (memo 0003): cohort + exclusion log
python scripts/06_draw_frozen_set.py     # frozen 100 (drawn ONCE, memo 0005) + CV folds
python scripts/07_build_connectomes.py   # r and Fisher z for all four atlases, cached
python scripts/08_verify_connectomes.py  # independent recomputation of a sample
pytest                                   # includes the leakage assertion
```

Or `make week2`. Script 06 never redraws an existing frozen set; it only checks its hash.
Script 07 reuses stored matrices unless an input changed (`--force` rebuilds).

## Running without the real data (fixture mode)

The real data is about 1 GB and is not in the repository. A small **synthetic** dataset in
exactly the real file formats is (`fixtures/`, decision memo 0014). One setting switches
the API to it:

```bash
NGX_DATA=fixtures python -m uvicorn neurographx.api.main:app --reload   # make api-fixtures
python scripts/smoke_api.py --data fixtures   # start the server and check it answers (CI runs this)
python scripts/build_fixtures.py --force      # regenerate after a file format changes
```

`/health` reports `"data_mode": "fixtures"`. Nothing measured on the fixture is a result.

## Reliability engine (FYP-I skeleton)

The reliability module (M5, memo 0016) re-runs the model with one thing changed at a time:
the atlas, the training seed, the training sample or the site left out. A grid definition
in `configs/reliability/` is expanded into a job manifest, and each finished job is logged
as one run with `"stage": "variant"`. The runner is resumable: run the same command again
and only the jobs not yet logged are run.

```bash
python scripts/run_reliability.py --spec configs/reliability/fixture_grid.yaml \
    --output /tmp/ngx-reliability --dry-run     # list the 16 jobs
python scripts/run_reliability.py --spec configs/reliability/fixture_grid.yaml \
    --output /tmp/ngx-reliability               # run them on the fixture
```

In FYP-I it runs on the synthetic fixture only; real ABIDE data is refused without
`--allow-real-data`, because the reliability finding is an FYP-II deliverable (memo 0015).

## The REST API

Start it with `make api` (real data) or `make api-fixtures`, then open
http://127.0.0.1:8000/docs for the interactive reference. The contract, including every
error, is decision memo 0013.

| Endpoint | Returns |
|---|---|
| `GET /health` | server status and data mode |
| `GET /participants` | every participant with quality status, gate, reasons and split; filters `site`, `group`, `qc_status` |
| `GET /participants/{id}` | one participant (`0050003` or `50003`) |
| `GET /atlases` | the four atlases: regions, data present, registered model |
| `GET /cohort/summary` | counts by quality gate, group, site and split |
| `GET /exclusions` | the exclusion log; filter `gate` |
| `GET /models`, `GET /models/{atlas}` | the registered model per atlas, with metrics and calibration |
| `GET /models/ensemble` | the four-atlas ensemble's recorded result (memo 0017); 404 until it is measured |
| `POST /analyses` | run one analysis (participant and atlas) and record it |
| `GET /analyses`, `GET /analyses/{id}` | analysis history, newest first; filters `participant_id`, `atlas` |
| `POST /analyses/{id}/regenerate` | re-run a past analysis with its original model; reports whether the result is identical |
| `GET /analyses/{id}/export` | one analysis record as a JSON or CSV file (`format=json` or `csv`) |

Errors always come back as `{"detail": "<plain sentence>"}` with 404, 405, 409, 422, 503 or,
for anything unexpected, 500 (`docs/api.md`).
`python scripts/build_db.py` rebuilds the SQLite view of the run log, the model registry
and the analysis log (`runs/neurographx.sqlite`, not committed).

## Checks before a demonstration

```bash
python scripts/check_integrity.py      # registry, run log, checkpoints, data files and analysis log agree
python scripts/benchmark_api.py        # analysis time on this machine's CPU (NFR-9), docs/reports/performance.md
python scripts/confound_check.py       # rewrites docs/reports/confound_check.md (site, motion, flat regions)
```

The integrity check also runs in CI on the fixture dataset (`--data fixtures`). The full
list for a release is [`docs/release/checklist.md`](docs/release/checklist.md).

> **Never request the `func_preproc` derivative.** The `rois_*` derivatives are small
> `.1D` text files. Everything else is a large `.nii.gz` volume.

## User manual

[NeuroGraph-X User Manual](docs/user_manual/NeuroGraphX_User_Manual.pdf) (PDF; the editable Word file is beside it):
installation, starting the system, every dashboard page, troubleshooting and maintenance.
For a first setup, follow [SETUP.md](SETUP.md).

## Repository layout

```
configs/          declared analysis choices, changed only through a decision memo
data/raw/         downloaded source data, not committed
data/interim/     intermediate artefacts, not committed
data/processed/   connectomes and features, not committed
data/frozen/      the frozen evaluation set, COMMITTED on purpose, never regenerated
data/splits/      QC cohort and training splits, COMMITTED, checked by the leakage test
fixtures/         small SYNTHETIC dataset in the real formats, for tests, CI and demos (memo 0014)
docs/decisions/   numbered decision memos, the reasoning behind every choice
docs/progress/    weekly plan and log, one folder per week
docs/reports/     generated reports and figures
src/neurographx/  the package, one subpackage per module
scripts/          numbered entry points, run in order
tests/            pytest suite, runs in CI on every push
```

## Conventions

- Anything that changes a result lives in `configs/` and is declared.
- Every analysis choice gets a numbered memo in `docs/decisions/`.
- Branches: `feature/<module>-<short-description>`, merged into `main` by pull request.
- Every pull request is read by at least one other member before merging.
- The test suite must pass before merging.
- Every training split lives in `data/splits/`. Nothing in `data/frozen/` is ever
  trained on; `tests/test_leakage.py` fails the build if it is.
