# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/amine-ba26/AI53_Phase2_Lab
- Expected model version: phase1-reference-v1
- Three class labels: angular_leaf_spot, bean_rust, healthy
- First pushed commit SHA: e8ea91a7034e64578b4055b60fd4070c3036479b

### Question 1 · Explanation

The model version identifies the supplied trained model artifact expected by the service. The Git SHA identifies the exact committed project snapshot, including the code and model handoff, so the starting state can be traced.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction): `{"label":"angular_leaf_spot","confidence":0.5016346573829651,"model_version":"phase1-reference-v1"}`

### Question 2 · Explanation

`/health` confirms that the service is responding, while `/ready` also checks that the model loaded and reports its version. Including the model version in each prediction makes it possible to identify which model produced the result and detect when a deployment serves an unexpected model.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: b223d41d9e812d2e5ce01571a90c4c7d3abb89b1
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): main
- Actions run URL: https://github.com/amine-ba26/AI53_Phase2_Lab/actions/runs/48403682957
- `tests` job status: PASS
- `docker-build` job status: PASS
- Container smoke result or first failed CI step: PASS GET /ready (model_version=phase1-reference-v1); PASS GET /health; PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

`needs: tests` makes the Docker build wait for the API test job to succeed, so an image is not built from a failing test run. After merging, checking the run for the exact `main` commit confirms the merged snapshot was tested on the target branch, rather than relying only on the pull request's trial-merge run.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: b223d41d9e812d2e5ce01571a90c4c7d3abb89b1
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): phase1-reference-v1
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any: None
- Earlier Render attempt, if switching to local (URL if available and reason for switching): N/A (Render was not attempted; local staging was selected).

### Question 4 · Explanation

No. `/health` only confirms that the service responds; it does not confirm that the intended model is loaded. I would compare `/ready` and `/predict` model versions with Checkpoint 1, verify the deployed commit SHA, and inspect the bundled model and startup logs before approving the deployment.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

The CURRENT batch has a K-S p-value of 0.8079631540901643, above the 0.05 threshold, so this test finds no brightness drift. The SHIFTED batch has a p-value of 1.6911233892144742e-17, below 0.05, so its brightness distribution is flagged as drift. Lower ambient light, changed camera exposure, or altered image processing could cause this shift. Drift checks compare input distributions; ground-truth labels are needed to compare predictions with the true classes and measure accuracy.

### Team decision · 5.5

Recommended action: REPAIR. The SHIFTED batch is much darker and is flagged for drift, while CURRENT is not. First investigate lighting, camera exposure, and preprocessing, correct the capture issue if confirmed, then monitor a new representative batch. Do not retrain from input drift alone.

If labeled images show lower accuracy after repair, compare the current model and the available alternative on the same representative labeled holdout, including per-class metrics. Switch only if the alternative meets the acceptance criteria without unacceptable regressions; retrain if neither model performs adequately or new training data is needed. In staging, verify the commit and model version, check `/ready`, `/health`, and representative `/predict` outputs, and run the smoke test before approving a release.
