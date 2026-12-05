# Parkinson's Disease Detection Through Gait Analysis

NUS IT1244 group project (team of 4). Uses vertical ground reaction force (VGRF) recordings to:

1. **Classify** Parkinson's disease (PD) vs. controls.
2. **Predict severity**: UPDRS motor score (UPDRSM) and Hoehn & Yahr (H&Y) stage.

All evaluation is participant-separated to avoid leakage from repeated recordings.

## Headline results

| Task | Result |
|---|---|
| PD classification (M4, 4 features, 33 held-out participants) | AUC 0.962, accuracy 0.909, sensitivity 89.5%, specificity 92.9% |
| H&Y stage (Random Forest, 47 gait + sensor features) | Pooled out-of-fold accuracy 65.6%, balanced accuracy 55.5%, stage MAE 0.188 vs. 0.258 baseline |
| UPDRSM (Ridge, gait features) | Limited signal: CV MAE 6.173 vs. 6.183 baseline |

M4 feature selection and H&Y representation choice reuse CV results, so those estimates are exploratory. See the [report](IT1244%20Report.pdf) for details and limitations.

## Repository structure

```
├── IT1244 Code.ipynb       Main notebook (run from the repo root)
├── IT1244 Report.pdf       Project report
├── requirements.txt        Pinned dependencies
├── LICENSE
├── data/
│   ├── subject_metadata.xls    Participant metadata
│   ├── dataset_manifest.csv    306 validated walk files with SHA-256 hashes
│   ├── dataset_README.md       Dataset description
│   ├── format.txt              Recording format
│   └── links.txt               Download link for the raw recordings
└── models/
    ├── task1_models.joblib         Fitted M0–M4 classifiers, input columns, held-out subject IDs
    ├── task2_updrsm_model.joblib   Gait-only Ridge reference (did not beat the constant baseline)
    └── task2_hy_model.joblib       H&Y Random Forest, includes stage mapping
```

The raw recordings (`data.zip`, 306 walk files) are not stored in this repository; see `data/links.txt`.

## 1. Requirements

Python 3.12 with Jupyter or Google Colab. A CPU is sufficient.

```bash
python -m pip install -r requirements.txt
```

Tested versions: numpy 2.3.5, pandas 2.2.3, scipy 1.17.0, scikit-learn 1.8.0, matplotlib 3.10.8 (≥ 3.9 required), seaborn 0.13.2, xlrd 2.0.1, joblib 1.5.3, ipykernel 7.4.0. Install JupyterLab separately if you need a local interface.

## 2. Run the full notebook

1. Download the dataset from the Google Drive folder in `data/links.txt`.
2. Place `data.zip` in the **repo root**, next to the notebook. If already extracted, keep exactly one copy of the recordings anywhere under the repo (extra copies duplicate subjects and stop execution).
3. Open `IT1244 Code.ipynb` from the repo root and choose **Restart Kernel / Session and Run All**. In Colab, upload the notebook, `data/subject_metadata.xls`, `data.zip` and `requirements.txt`, then run `!pip install -r requirements.txt`.

| Steps | Content |
|---|---|
| 0–13 | PD classification |
| 14–22 | Severity prediction |
| 23 | Reloads saved models and checks results |

**Expected output:** 306 walk files, 165 reference subjects and two final `PASS` messages (about 90 seconds on a CPU).

A full run writes `results/` (CSVs) and `figures/` (PNGs) into the working folder. It does not modify the packaged copies in `models/`.

## 3. Load saved models without retraining

The example uses `results/baseline_dataset.csv`, a feature table produced by the notebook (Steps 0–5). Raw walk files cannot be passed directly to the saved models. Run from the repo root.

```python
import joblib
import pandas as pd
from sklearn.metrics import accuracy_score, roc_auc_score

saved = joblib.load("models/task1_models.joblib")
df = pd.read_csv("results/baseline_dataset.csv").set_index("subject_id")
test = df.loc[saved["test_subject_ids"]]

name = saved["final_model_name"]
model = saved["models"][name]
X_test = test[saved["features"][name]]

predictions = model.predict(X_test)
probabilities = model.predict_proba(X_test)[:, 1]

print("Accuracy:", round(accuracy_score(test["label"], predictions), 3))
print("AUC:", round(roc_auc_score(test["label"], probabilities), 3))
```

Expected M4 output: **Accuracy 0.909, AUC 0.962** on 33 held-out participants (0 = control, 1 = PD).

For severity models, load the relevant `.joblib` dictionary and call `saved["model"].predict(df[saved["features"]])` on PD rows. Map H&Y codes through `saved["code_to_stage"]`. These are fitted-model predictions, not CV estimates.

Only load `.joblib` files you trust, since they can execute code on load.

## 4. Reproducibility notes

- Seed is 42; use the stored feature order and preprocessing.
- Reading `.xls` requires `xlrd`.
- Duplicate-subject errors usually mean more than one extracted copy of the recordings exists.
- Missing inputs: check file names and the working folder.

<details>
<summary>Report figures and their sources</summary>

| Report figure | Source |
|---|---|
| A2 RFE curve | `fig1_choose_k.png`, `rfe_feature_counts.csv` (Step 10) |
| A3 M4 feature distributions | `fig_task1_features_by_group.png` (Step 10) |
| A4 Train/test split | Step 7 counts: train 74 PD / 58 controls, test 19 PD / 14 controls |
| A5 / Table 1 Classification summary | `table1_cv.csv`, `table2_test.csv` (Steps 11–12) |
| A6 Severity distributions | `fig7_severity_distributions.png` (Step 14) |
| B1 Severity by study | `fig8_severity_by_study.png` (Step 14) |
| B2 UPDRSM comparisons | `task2_updrsm_cv.csv` (Step 16) |
| B3 H&Y configuration comparison | `task2_hy_cv.csv` (Step 19) |
| B4 Same-participant target comparison | `severity_target_comparison.csv` (Step 22) |

A1 (age distribution), A4 (split chart) and C (pipeline diagram) were prepared separately from the notebook.

</details>

## Authors

Chin Yung Xuen, Tiu Xin Yun, Tai Qi Xuan, Justin Ho Junting. National University of Singapore.
