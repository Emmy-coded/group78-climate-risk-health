# Group 78 Capstone — Climate Risk & Health Prediction

**Cohort:** Data Science & ML — Cohort 1 (The Incubator Hub)  
**Group Leader:** Adedeji Emmanuel Ayodeji  
**Submission Deadline:** Monday, December 7, 2026 (11:59 PM)

## Overview
Binary classification model predicting climate-sensitive mortality (`is_climate_sensitive`) using 3,146 labeled records spanning 39 locations (2007–2022). Per instructor guidance, this project uses only the labeled training dataset (`climate_train.csv`) to build internal train, validation, and holdout test splits.

## Key Technical Note (Validation Strategy)
Records are clustered across 39 geographic locations. To prevent spatial data leakage and ensure the model generalizes to unseen communities, do **not** use random splits:
- Hold out ~20% of locations as an unseen local test set using `GroupShuffleSplit` (grouped by `location`).
- Perform model selection and hyperparameter tuning on the remaining 80% using 5-fold `GroupKFold` (grouped by `location`).

## Folder Structure
- `data/` — `climate_train.csv`, `data_dictionary.csv`, and `downloaded_climate_features_data_dictionary.csv`
- `notebooks/` — Numbered EDA, feature engineering, and modeling notebooks
- `outputs/` — Exported charts (PNG) and model evaluation summaries
- `deliverables/` — Project report, presentation slides, and active-member cover page

## Rules
1. Upload work via a Pull Request (do not overwrite `main` directly).
2. All code and writing must be 100% original (no plagiarism or AI-generated copy-paste).
3. Only active contributors with completed tasks will be listed on the cover page.
