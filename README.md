# Group 78 Capstone — Climate Risk & Health Prediction

**Cohort:** Data Science & ML — Cohort 1 (The Incubator Hub)  
**Group Leader:** Adedeji Emmanuel Ayodeji  
**Submission Deadline:** Monday, December 7, 2026 (11:59 PM)

## Overview
Binary classification model predicting climate-sensitive mortality (`is_climate_sensitive`) across 3,146 training records and 1,030 test records.

## Key Technical Note
Train (39 locations) and Test (11 locations) share only 1 overlapping location. All model validation must use `GroupKFold` grouped by `location` rather than random splits.

## Folder Structure
- `data/` — `climate_train.csv`, `climate_test.csv`, and data dictionaries
- `notebooks/` — Numbered EDA, feature engineering, and modeling notebooks
- `outputs/` — Exported charts (PNG) and test prediction files
- `deliverables/` — Report section, slides, and active-member cover page

## Rules
1. Upload work via a Pull Request (do not overwrite `main` directly).
2. All code and writing must be 100% original (no plagiarism or AI-generated copy-paste).
3. Only active contributors with completed tasks will be listed on the cover page.
