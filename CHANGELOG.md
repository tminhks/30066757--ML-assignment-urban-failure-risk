# Changelog

## v7 – current (`urban_failure.ipynb`)
- Split is made first on the raw data (stratified on the label only); the fixed cleaning rules are then applied to train and test separately. The >80 cut is read from the training histogram only.
- Both histograms use 1.5-unit bins.
- Results identical to v6 (the split depends only on the label).

## v6 (`history/urban_failure_v6.ipynb`)
- Model selection changed from a 1-SD rule (22 shortlisted) to the one-SE rule (SE = SD/√5; 19 shortlisted).
- Prints unrounded CV AUC for the top settings and a ddof = 1 sensitivity check.
- The two material_flexibility readings of 91.16 are described as "suspected error" instead of a confirmed error.

## v5 (`history/urban_failure_v5.ipynb`)
- First full version: audit, cleaning, 33 configurations with 5-fold CV, final logistic regression, group audit, season ablation.
