# PathSnap: GPS map-matching with a learned classifier and an HMM

**PathSnap takes a vehicle's noisy GPS trace and works out which road it was actually on at every moment.**
For each GPS point it finds nearby road segments, scores each one with a trained classifier, then runs an HMM with
Viterbi decoding to pick a connected, drivable sequence of roads on the trip's directed road network. A FastAPI
service serves the model, and a React + Leaflet interface lets an evaluator pick a trip and see the reconstructed
route and its accuracy.

![Folium map of a student-test trip: the classifier + HMM route in blue over the raw GPS points and the road network](report/figures/system/folium-00000091.png)

| | |
|---|---|
| **Headline** | **87.8 % Top-1 accuracy and 99.96 % route continuity** on 10 held-out evaluator trips the system had never seen (19,674 GPS points) |
| **Model** | 5 models compared with grouped cross-validation → HistGradientBoosting, tuned with Optuna TPE → HMM/Viterbi decoding on the road graph |
| **Stack** | Python 3.12 · scikit-learn · Optuna · NetworkX · pyproj · Folium · FastAPI · React 19 + TypeScript + Leaflet · Playwright |
| **Report** | [PathSnap_Technical_Report.pdf](report/PathSnap_Technical_Report.pdf) ([download](https://github.com/VismayHS/PathSnap/raw/main/report/PathSnap_Technical_Report.pdf)) |
| **Event** | UE24CS352A Machine Learning hackathon, PES University (RR Campus), Team PT-081 |

---

## Contents

1. [How it works](#how-it-works)
2. [Results](#results)
3. [Maps and screenshots](#maps-and-screenshots)
4. [Run locally](#run-locally)
5. [Use the trained model](#use-the-trained-model)
6. [Reproduce the experiments](#reproduce-the-experiments)
7. [Repository layout](#repository-layout)
8. [Documentation](#documentation)
9. [Team](#team)
10. [Integrity and AI assistance](#integrity-and-ai-assistance)

---

## How it works

![Architecture: offline training (candidates, features, five-model selection, Optuna tuning, model bundle), the serving pipeline from FastAPI through clean, candidates, classifier, HMM and Viterbi to the route, and server-side scoring](docs/architecture.svg)

- **Labels.** A `.route` file lists the roads travelled in order; it is not one label per GPS point. Per-point labels for training and scoring come from an order-preserving alignment: [`docs/ml/scoring-policy.md`](docs/ml/scoring-policy.md).
- **Data partitions.** 80 training trips for fitting, cross-validation and tuning. 10 student-test trips for comparison. 10 reserved evaluator trips for the final evaluation only.
- **Method details:** [`docs/ml/hmm-method.md`](docs/ml/hmm-method.md) and the report.

---

## Results

### Final evaluation: the 10 reserved evaluator trips

The reserved trips were run **once**, on the frozen final system (commit `603b42f`, model `hgb-hmm-v1`), through the API in evaluator mode. Scoring happened only on the server, after prediction. Nothing was explored, trained, tuned or re-selected using these trips, and only aggregate metrics are kept: [`results/system/evaluator-run-01-aggregate.json`](results/system/evaluator-run-01-aggregate.json).

| Trip | Points | Top-1 accuracy | Macro F1 | Route continuity | Route pieces | Server time |
|---|---|---|---|---|---|---|
| 00000015 | 6,854 | 79.0% | 0.426 | 99.94% | 5 | 2.8 s |
| 00000017 | 1,346 | 87.5% | 0.764 | 99.93% | 2 | 2.3 s |
| 00000023 | 458 | 91.3% | 0.669 | 100.00% | 1 | 0.4 s |
| 00000030 | 654 | 81.8% | 0.759 | 100.00% | 1 | 0.8 s |
| 00000049 | 2,642 | 98.1% | 0.952 | 99.96% | 2 | 2.0 s |
| 00000059 | 1,031 | 91.0% | 0.763 | 100.00% | 1 | 1.3 s |
| 00000067 | 916 | 95.5% | 0.879 | 100.00% | 1 | 0.6 s |
| 00000073 | 1,144 | 95.8% | 0.896 | 100.00% | 6 | 1.1 s |
| 00000087 | 1,399 | 98.1% | 0.960 | 100.00% | 1 | 2.7 s |
| 00000094 | 3,230 | 88.5% | 0.794 | 99.94% | 3 | 3.6 s |
| **All 10** | **19,674** | **87.8%** (pooled) | **0.786** (mean) | **99.96%** (pooled) | **23** | |

- **87.8% Top-1 accuracy on trips the system had never seen**, in line with the 88.5% on the student-test trips, so the model generalises.
- **99.96% route continuity:** the predicted routes are almost entirely connected and drivable.
- Four trips scored above 95% accuracy, and five trips were reconstructed as a single connected route.


### Five models compared

All five models use the same candidate features. Each was evaluated with 5-fold **grouped** cross-validation over the 80 training trips (a trip never appears in both training and validation), then refit on all training trips and run on the 10 student-test trips. Source: [`results/experiments/baselines-local-v1/summary.json`](results/experiments/baselines-local-v1/summary.json).

| Model | Family | CV Macro F1 | Student-test Top-1 accuracy | Student-test Macro F1 | Student-test log loss | Route continuity | Total time |
|---|---|---|---|---|---|---|---|
| Logistic Regression | regularised linear | 0.635 ± 0.017 | 81.7% | 0.650 | 0.573 | 93.6% | 24 s |
| Distance-weighted KNN | instance based | 0.666 ± 0.016 | 83.8% | 0.706 | 0.866 | 94.1% | 303 s |
| Random Forest | bagged trees | 0.721 ± 0.019 | 85.9% | 0.766 | 0.373 | 94.9% | 161 s |
| Extra Trees | extremely randomised trees | 0.703 ± 0.016 | 85.3% | 0.736 | 0.415 | 95.0% | 41 s |
| **HistGradientBoosting (selected)** | histogram gradient boosting | **0.725 ± 0.017** | 85.8% | 0.767 | **0.361** | 95.1% | 26 s |

HistGradientBoosting was **selected on training cross-validation Macro F1**, where it scored highest, and it was also one of the fastest models and had the lowest log loss. Selection used cross-validation, not test results. The reasoning is in [`docs/ml/model-selection.md`](docs/ml/model-selection.md). Model fitting uses at most 400 scorable points per training trip; validation and testing use every point.

<p align="center"><img src="results/figures/baselines-v1/training-cv-macro-f1.png" alt="Mean grouped-CV Macro F1 of the five models, with the standard deviation across folds" width="720"></p>

### Bayesian tuning (Optuna TPE)

12 trials: 4 random start-up trials, then 8 trials guided by the earlier results. Each trial was a full 5-fold grouped cross-validation on the training trips only. The CV Macro F1 went from **0.7252 (untuned) to 0.7297 (tuned)**. The full study and every trial are in [`results/hpo/hgb-tpe-v1/`](results/hpo/hgb-tpe-v1/).

<p align="center"><img src="results/figures/final-v1/bayesian-trials.png" alt="Optuna TPE history: CV Macro F1 of each trial and the best so far" width="720"></p>

### Effect of HMM/Viterbi decoding (student-test trips)

Source: [`results/hmm/hgb-hmm-v1/summary.json`](results/hmm/hgb-hmm-v1/summary.json).

| 10 student-test trips (19,143 scorable points) | Tuned classifier only | **Tuned classifier + HMM/Viterbi (final)** |
|---|---|---|
| Top-1 accuracy | 86.0% | **88.5%** |
| Macro F1 (per trip, averaged) | 0.771 | **0.851** |
| Precision (macro) | 0.795 | **0.865** |
| Recall (macro) | 0.769 | **0.857** |
| Route continuity | 95.0% | **99.9%** |
| Candidate miss rate | 0.4% | 0.4% |
| Log loss (classifier scores) | 0.352 | 0.352 |
| Disconnected route pieces (all 10 trips) | 974 | **28** |

- The HMM turns a fragmented route (974 pieces) into an almost fully connected one (28 pieces).
- It raises accuracy by 2.5 points and Macro F1 by 0.08.
- Log loss is identical because it measures the classifier's scores, which the HMM does not change.

<p align="center"><img src="results/figures/final-v1/classifier-hmm.png" alt="Classifier only vs classifier + HMM/Viterbi on the student-test trips: accuracy, macro F1, continuity and arc similarity" width="720"></p>

---

## Maps and screenshots

![Folium map of student-test trip 00000007](report/figures/system/folium-00000007.png)

Layers: **blue** classifier + HMM route, **purple dashed** classifier only, **green** reference route (development trips only), **orange** raw GPS points, **grey** nearby road network.

The interactive maps for all 10 student-test trips are in [`maps/hgb-hmm-v1/`](maps/hgb-hmm-v1/). To view them, run `python3 -m http.server 8001 --directory maps/hgb-hmm-v1` and open <http://localhost:8001/>.

**Evaluator UI:** pick a trip and the reconstructed route appears on the map with its accuracy, F1 and continuity.

![Evaluator mode in the UI: reconstructed route on the map with per-trip accuracy, F1 and continuity](report/figures/system/ui-evaluator-result.png)

| UI on a phone-sized screen | Error state with request ID and retry | Evaluator data not provided: no substitute trips |
|---|---|---|
| ![UI 390](report/figures/system/ui-result-390.png) | ![UI error](report/figures/system/ui-error.png) | ![UI evaluator](report/figures/system/ui-evaluator-unconfigured.png) |

All screenshots are real captures of the trained model. The error screenshot uses a simulated server error from the browser tests.

---

## Run locally

**You need:** Python 3.12, Node 20+, and the dataset folder (`Student_folder/` with `train/` and `student_test/`). The data is not in this repository, so the demo can't run without it.

**1. Start the API** (terminal 1)

```bash
git clone https://github.com/VismayHS/PathSnap.git && cd PathSnap
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.lock.txt

export PATHSNAP_MODE=development
export PATHSNAP_DATA_ROOT=/absolute/path/to/Student_folder
export PATHSNAP_BUNDLE_ROOT="$PWD/artifacts/hgb-hmm-v1"   # the final trained model
.venv/bin/python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

`curl http://127.0.0.1:8000/health` should show `"ready": true`.

**2. Start the UI** (terminal 2)

```bash
cd PathSnap/ui
npm ci
npm run build && npm run preview    # open http://localhost:4173
```

The UI calls the API on port 8000 of the same machine, and the API already accepts requests from `http://localhost:4173`, so nothing else needs configuring. Pick a trip and press **Reconstruct route**.

- **Windows:** use `py -3.12 -m venv .venv`, `.venv\Scripts\python` and `$env:NAME = "value"` in place of `export`. The full PowerShell steps are in [docs/deployment/two-laptops.md](docs/deployment/two-laptops.md).
- **Reserved evaluator trips:** set `PATHSNAP_MODE=evaluator` and `PATHSNAP_EVALUATOR_ROOT=/absolute/path/to/evaluator_test` before starting the API.
- **Two laptops (how it was demoed):** start the API with `--host 0.0.0.0` and `PATHSNAP_CORS_ORIGINS="http://<LAPTOP2-IP>:4173,http://localhost:4173"`. On the UI laptop, run `echo "VITE_PATHSNAP_API_URL=http://<LAPTOP1-IP>:8000" > .env.local` inside `ui/` before building. Firewall settings and troubleshooting are in the [two-laptop guide](docs/deployment/two-laptops.md).

---

## Use the trained model

The final model is committed in [`artifacts/hgb-hmm-v1/`](artifacts/hgb-hmm-v1/): the classifier, the decoder settings, the feature schema and a checksummed manifest. You can predict without retraining. The command line, Python and the API all call the same `predict_trip` function, and none of them reads the reference route.

### Command line

```bash
.venv/bin/python -m src.pipeline --data-root /absolute/path/to/Student_folder \
    --bundle-root artifacts/hgb-hmm-v1 --trip 00000052 --output predictions/00000052.json
```

This writes the full prediction to the output file, which must not exist yet. It also prints a one-line summary: trip, model, number of GPS points, route pieces and per-stage timings in ms. The command line reads the 10 student-test trips.

### Python

```python
from pathlib import Path
from src.contracts import PipelineSettings, PredictOptions
from src.pipeline import load_model_bundle, load_prediction_input, predict_trip

settings = PipelineSettings(data_root=Path("/absolute/path/to/Student_folder"),
                            bundle_root=Path("artifacts/hgb-hmm-v1"))
bundle = load_model_bundle(settings)                      # load once, reuse for every trip
trip = load_prediction_input("00000052", "development", settings)
prediction = predict_trip(trip, bundle, PredictOptions())

print(prediction.observation_count, len(prediction.route), prediction.timings_ms)
for piece in prediction.route:                            # one entry per connected stretch of road
    print(piece.first_index, piece.last_index, len(piece.arcs))
```

### HTTP API

```bash
curl -s -X POST http://127.0.0.1:8000/predict \
     -H "Content-Type: application/json" -d '{"trip_id": "00000052"}'
```

| Endpoint | Returns |
|---|---|
| `GET /health` | Readiness, mode and model |
| `GET /trips` | The trip IDs allowed in the current mode |
| `POST /predict` | The prediction for one trip (fields below) |

| `/predict` field | What it holds |
|---|---|
| `observations[]` | One entry per GPS point: `status`, the matched road (`arc_id`), the `snapped` position, `distance_m` to that road, the classifier `score` and `candidate_count` |
| `route` | GeoJSON, one line per connected stretch of predicted road |
| `network` | The nearby road segments, for drawing the map |
| `model`, `timings`, `warnings` | Model identity, per-stage timings in ms, and any data warnings |
| `evaluation` | Aggregate metrics only (Top-1 accuracy, macro F1 and so on), computed on the server after prediction. It never includes per-point labels. |

Every response carries an `X-Request-ID` that also appears in the API's log. The full contract is in [`contracts/interfaces.md`](contracts/interfaces.md) and [`contracts/http.schema.json`](contracts/http.schema.json); [`contracts/fixtures/`](contracts/fixtures/) has a complete (synthetic) example response.

---

## Reproduce the experiments

```bash
# 0. environment and tests
.venv/bin/python -m pip install -r requirements.lock.txt
.venv/bin/python -m pytest tests -q

# 1. validate all 90 permitted trips and run the EDA
.venv/bin/python -m src.data_processing.inspect --data-root $PATHSNAP_DATA_ROOT --output results/eda/my-run

# 2. build the candidate/feature cache and the grouped folds
.venv/bin/python -m src.models.prepare --data-root $PATHSNAP_DATA_ROOT --cache data/processed/candidate-v1 --evidence results/eda/preparation-my-run

# 3. five-model grouped cross-validation and student-test runs (about 9 min at 2 threads)
.venv/bin/python -m src.models.experiments --cache data/processed/candidate-v1 --output results/experiments/my-baselines

# 4. Bayesian tuning of the selected model (12 Optuna TPE trials, about 3 min)
.venv/bin/python -m src.hpo.search --cache data/processed/candidate-v1 --output results/hpo/my-tpe --trials 12 --threads 4

# 5. classifier only vs HMM on the student-test trips, and export the model bundle
#    (point --baseline/--hpo at my-baselines and my-tpe to use your own runs)
.venv/bin/python -m src.hmm.compare --data-root $PATHSNAP_DATA_ROOT \
    --baseline results/experiments/baselines-local-v1/summary.json --hpo results/hpo/hgb-tpe-v1/summary.json \
    --bundle-output artifacts/my-bundle --output results/hmm/my-comparison

# 6. Folium maps and the report PDF
.venv/bin/python -m src.visualisation.folium.make_maps --input results/hmm/hgb-hmm-v1/visualisation --output maps/my-maps
.venv/bin/python -m src.evaluation.scientific_report   # regenerates the scientific tables from saved results (report/build/)
.venv/bin/python scripts/build_report.py
```

The exact run IDs behind every committed result are in [`docs/ml/reproduce.md`](docs/ml/reproduce.md). Every results folder records its source commit, data fingerprint, seed, configuration and timings.

---

## Repository layout

| Folder | What's inside |
|---|---|
| `src/data_processing/` | Reading and validating trip files, cleaning, metre geometry, candidate search |
| `src/features/` | Candidate features |
| `src/models/` | The five models, cross-validation runner, model export |
| `src/hpo/` | Bayesian optimisation with Optuna TPE |
| `src/hmm/` | Directed road graph, Viterbi decoder, classifier vs HMM comparison |
| `src/evaluation/` | Label alignment, the server-side scorer, metrics, confusion matrices |
| `src/visualisation/` | Plots (`plots/`) and the Folium map generator (`folium/`) |
| `src/pipeline.py` | The single prediction path used by the API and the command line |
| `api/` | FastAPI service |
| `ui/` | React + TypeScript evaluator UI, with browser tests in `ui/tests/` |
| `artifacts/hgb-hmm-v1/` | The final trained model, with checksums verified at API startup |
| `results/` | Records, summaries, figures and logs for every experiment |
| `maps/` | Interactive Folium maps for the 10 student-test trips |
| `report/` | The technical report PDF and its sources |
| `configs/`, `contracts/` | Data and experiment settings; interfaces between pipeline, API and UI |
| `tests/` | Science, API (contract and leakage) and integration tests |
| `docs/` | Method notes and the deployment guide |

---

## Documentation

| Topic | Read |
|---|---|
| Full write-up | [`report/PathSnap_Technical_Report.pdf`](report/PathSnap_Technical_Report.pdf) |
| Data, labels and scoring | [`docs/ml/scoring-policy.md`](docs/ml/scoring-policy.md), [`data/README.md`](data/README.md) |
| Model choice | [`docs/ml/model-selection.md`](docs/ml/model-selection.md) |
| HMM and Viterbi | [`docs/ml/hmm-method.md`](docs/ml/hmm-method.md) |
| Two-laptop deployment | [`docs/deployment/two-laptops.md`](docs/deployment/two-laptops.md) |

---

## Team

Team PT-081 (Section F): Vismay H S, Vismaya G, Vudutha Kundhan, Y B Halli Viswanathareddy Bhavana.

---

## Integrity and AI assistance

- **Independent work.** No code, weights or results were shared with or taken from other teams.
- **Evidence.** Every number here and in the report comes from code and run records in this repository.
- **Evaluator data.** The reserved trips were never used for training, tuning or model selection. Their reference routes never leave the server's scoring step. The development Folium maps in `maps/` show reference routes for student-test trips only, and are not used by the API or UI.
- **AI assistance.** AI coding assistants were used substantially, under the team's direction. The disclosure statement is in the report.
