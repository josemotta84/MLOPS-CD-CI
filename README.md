# MLflow deployment pipeline

> A minimal train, validate, ship pipeline: every push trains a model, logs it to MLflow, and blocks the artifact unless it passes a metric quality gate.

[![MLOps Pipeline](https://github.com/josemotta84/mlflow-deployment-pipeline/actions/workflows/mlflow-ci.yml/badge.svg)](https://github.com/josemotta84/mlflow-deployment-pipeline/actions/workflows/mlflow-ci.yml)

## The problem

A model that trains fine on a laptop can still ship broken: wrong feature count, a silent regression in error, no record of which run produced the file in production. This repo is the smallest pipeline that guards against those three failures, so the pattern can be reused on a real model.

## How it works

```
push / PR to main
      │
      ▼
make train      src/train.py     train, log params + metrics + signed model to MLflow, save model.pkl
      │
      ▼
make validate   src/validate.py  reload model.pkl, recompute MSE on the same held-out split
      │                          exit 1 if MSE > threshold  ──►  job fails, nothing is uploaded
      ▼
upload artifacts                 model.pkl + the full mlruns/ directory (kept 30 days)
```

- **Experiment tracking:** each run logs model type, split parameters and MSE to a file-based MLflow store, so any artifact can be traced back to the run that made it.
- **Model signature:** the model is logged with an inferred input/output signature, so a feature mismatch fails loudly instead of predicting garbage.
- **Quality gate:** `validate.py` exits non-zero if test MSE is above the threshold, which fails the GitHub Actions job before any artifact is uploaded.
- **Reproducibility:** training and validation use the same seed and split, and dependencies are pinned.

The model itself is deliberately simple (linear regression on scikit-learn's built-in diabetes dataset, 442 patients, 10 features) so the focus stays on the pipeline.

## Results

| Check | Value |
|---|---|
| Test MSE (linear regression) | ~2,900 |
| Quality gate threshold | 5,000 |
| Latest CI run | see badge above |

## What I'd do differently

- **Gate on improvement, not a fixed number.** A static threshold passes a model that got worse but stayed under 5,000. Comparing against the last accepted run in MLflow would catch regressions.
- **Use a model registry.** Promote runs through MLflow's registry stages instead of uploading a pickle as a CI artifact.
- **Add a baseline to the gate.** Requiring the model to beat a predict-the-mean baseline makes the threshold mean something.

## Run it

```bash
git clone https://github.com/josemotta84/mlflow-deployment-pipeline.git
cd mlflow-deployment-pipeline
pip install -r requirements.txt
make pipeline        # train, then validate
mlflow ui            # browse runs at http://127.0.0.1:5000
```

## Stack

Python · scikit-learn · MLflow · GitHub Actions · Make

---
Built for the MSc in Data Science at Universidad EAN. MIT License · [Jose Motta](https://github.com/josemotta84)
