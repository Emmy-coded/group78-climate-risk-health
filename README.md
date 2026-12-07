# Climate Risk and Health Prediction

The Incubator Hub | Cohort 1 | Group 78

**AI-assisted project materials.** Not independently authored; the institution prohibits AI-generated assessed submissions.

## Objective
Classify whether recorded deaths are climate-sensitive; evaluate generalization to unseen locations.

## Reproduce
Place the supplied `climate_train.csv` in `data/`. Install `requirements.txt` in a clean environment. Open the notebooks in order or run `python run_project.py --track climate` from this directory. The notebooks include all core source code; the saved output tables and charts are from the executed pipeline (seed 42).

## Validation
GroupShuffleSplit holds out 8 of 39 locations; five-fold GroupKFold uses the remaining 31 locations. The holdout contains 453 observations. Zero development/test group overlap.

## Final results
LightGBM (raw); roc_auc 0.8120 | log_loss 0.4844 | f1 0.7919 | precision 0.7893 | recall 0.7946 | accuracy 0.7263.

## Limitations
Small and uneven location groups; age zero may represent infancy; climate measurement units must be checked against documentation. External environmental measurements were not supplied. Date-at-death restricts prospective use. Fixed model settings; no exhaustive hyperparameter search. 

## Contents
- `notebooks/`: EDA and modeling notebooks
- `outputs/`: verified tables, charts and execution log
- `deliverables/`: AI-assisted report and presentation for review
- `data/`: data dictionary, original training CSV not redistributed
