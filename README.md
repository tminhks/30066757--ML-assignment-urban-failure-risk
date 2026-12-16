# Urban Infrastructure Failure Risk

**CSCU9M5 Introduction to Machine Learning – individual assignment**
**Student number: 30066757**

This repository holds the code, data and results behind my A3 poster. Every number on the poster is printed by a cell in one notebook, so each figure can be checked against its source.

---

## Quick guide for the marker

| I want to… | Go to |
|---|---|
| See all results without running anything | Open [`urban_failure.ipynb`](urban_failure.ipynb) on GitHub – outputs are saved in the notebook |
| Check a number on the poster | Use the table in [Poster section → code](#poster-section--code) below |
| See every model and hyperparameter tried | [`out/cv_results.csv`](out/cv_results.csv) (33 rows, one per configuration) |
| See how the work developed | [`CHANGELOG.md`](CHANGELOG.md) and the earlier notebooks in [`history/`](history/) |
| Re-run everything | [How to run](#how-to-run) – takes under a minute |

---

## Repository contents

```
urban-failure-risk/
├── urban_failure.ipynb     main notebook (final version, outputs saved)
├── urbandata.csv           dataset provided for the assignment
├── out/
│   └── cv_results.csv      cross-validation results for all 33 configurations
├── history/
│   ├── urban_failure_v5.ipynb   first full version
│   └── urban_failure_v6.ipynb   second version
├── CHANGELOG.md            what changed between versions
├── requirements.txt        Python packages
└── README.md
```

---

## Poster section → code

The notebook cells are tagged `[C1]` to `[C11]` in their first line.

| Poster section | What it shows | Notebook cell |
|---|---|---|
| 1. Student number | 30066757 | – |
| 2. Project Methodology | Audit (456 blocks, 12 columns, 11 blanks); stratified 80/20 split (364 train / 92 test); 5-fold stratified CV | [C1], [C3] |
| 3. Data Understanding | Variable types and use; inspector_id χ² test (p = 0.44); consequence of keeping inspection_season | [C2], [C9], [C10] |
| 4. Data Preparation | material_flexibility histogram; two readings of 91.16 treated as suspected errors; two label typos fixed | [C3], [C11] |
| 5. Models & Hyperparameters | 32 settings + majority baseline, ranked by mean CV ROC AUC; one-SE selection rule | [C4], [C5] |
| 6. Final Model & Results | Logistic regression (C = 1) refit on all 364 training rows, tested once on 92; confusion matrix; bootstrap 95% CIs | [C6] |
| 7. Insights | Model weights; out-of-fold group audit by season, window and inspector; CV AUC with and without season | [C7], [C8], [C9] |

---

## Method

1. **Audit.** 456 inspection records, 12 columns, 37% failures, 11 missing cells.
2. **Split.** Stratified 80/20 on the label (`random_state = 42`): 364 training rows and 92 test rows. The test set is not used again until the final evaluation.
3. **Fixed cleaning rules,** applied to each set separately (nothing is learned from the data):
   - label typos `sumer` → `summer` and `morni7ng` → `morning`;
   - material_flexibility values above 80 (two readings of 91.16, both in the training set) set to missing;
   - `inspector_id` kept only for the bias audit, not used as a feature.
4. **Cross-validation.** 5-fold stratified CV on the 364 training rows. Median imputation, standard scaling and one-hot encoding sit inside a scikit-learn `Pipeline`, so they are fitted on each training fold only.
5. **Experiments.** 33 configurations, all scored with the same folds:

   | Model | Hyperparameters tried |
   |---|---|
   | Majority baseline | – |
   | Logistic regression | C ∈ {0.01, 0.1, 1, 10, 100} |
   | Decision tree | max_depth ∈ {2, 3, 4, 6, none} × min_samples_leaf ∈ {1, 5, 10} |
   | Neural network (MLP) | hidden layers ∈ {(5,), (10,), (20,), (10,10)} × α ∈ {0.0001, 0.01, 1} |

6. **Selection.** The best mean CV AUC was an MLP (10,), α = 1 (0.9636). Using the one-SE rule (SE = SD/√5 = 0.014), 19 settings fall within one standard error. Logistic regression C = 1 (0.9623) was chosen from this shortlist because its weights are additive and readable, at a cost of 0.0013 CV AUC.
7. **Final evaluation.** Refit on all 364 training rows, then scored once on the 92 test rows.

---

## Key results

**Final model on the held-out test set (92 blocks, 34 failures)**

| Metric | Value | 95% bootstrap CI |
|---|---|---|
| ROC AUC | 0.996 | 0.987 – 1.000 |
| Accuracy | 0.978 | 0.946 – 1.000 |
| Precision | 1.00 | – |
| Recall | 0.94 | 0.85 – 1.00 |
| F1 | 0.97 | – |

Confusion matrix: TN 58, FP 0, FN 2, TP 32.

Mean cross-validation results for the same model: AUC 0.962, F1 0.879, recall 0.858. Because the test set is small, the CV figures are the more reliable guide.

**Main insights**
- inspection_season carries the largest weight (summer vs winter: 3.95 log-odds). Removing it lowers CV AUC from 0.962 to 0.923.
- asset_density is the strongest numeric predictor (+0.98 log-odds per SD).
- Out-of-fold recall is lowest for spring and winter, where failures are rare; the test set has no spring or winter failures, so these groups need further validation.

---

## How to run

Requires Python 3.11 or later.

```bash
pip install -r requirements.txt
jupyter notebook urban_failure.ipynb
```

Then choose **Run All**. `urbandata.csv` must stay in the same folder as the notebook. All random steps use `random_state = 42`, so the outputs match the saved ones. Developed with scikit-learn 1.9.1, pandas 3.0.5, NumPy 2.5.3 and SciPy 1.18.1.

---

## Version history

The work went through three notebook versions; see [`CHANGELOG.md`](CHANGELOG.md). Results are the same in all three. The later versions changed the order of the cleaning and split steps, the model-selection rule (1 SD → one standard error) and the histogram bins.

## AI use

The code and poster were developed with AI assistance, as permitted by the module's statement on the use of AI.
