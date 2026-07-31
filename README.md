# Pima Indians Diabetes — Multi-Model Benchmark Suite

Endocrinology Screening: Side-by-side benchmark across linear, bagging, and boosting families on the Pima Indians Diabetes dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.7143, f1=0.7084 |
| RandomForest | accuracy=0.7532, f1=0.7465 |
| ExtraTrees | accuracy=0.7468, f1=0.7423 |
| HistGradientBoosting | accuracy=0.7727, f1=0.7687 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-07-21`) represent a synthetic retrospective demonstration timeline.
