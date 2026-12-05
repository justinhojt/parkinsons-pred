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

M4 feature selection and H&Y representation choice reuse CV results, so those estimates are exploratory. See the report for details and limitations.

## Repository structure

```
├── Finaldraft_IT1244.ipynb   Main notebook (run from the repo root)
├── requirements.txt          Pinned dependencies
├── report/
│   └── IT1244_Report.pdf     Project report
├── data/
│   ├── subject_metadata.xls  Participant metadata
│   ├── dataset_manifest.csv  306 validated walk files with SHA-256 hashes
│   ├── dataset_README.md     Dataset description
│   ├── format.txt            Recording format
│   └── links.txt             Download link for the raw recordings
└── models/
    ├── task1_models.joblib       Fitted M0–M4 classifiers, input columns, held-out subject IDs
    ├── task2_updrsm_model.joblib Gait-only Ridge reference (did not beat the constant baseline)
    └── task2_hy_model.joblib     H&Y Random Forest (47 gait + sensor features), includes stage mapping
```

The raw recordings (`data.zip`, 306 walk files) are not stored in this repository; see `data/links.txt`.

## 1. Requirements

Python 3.12 with Jupyter or Google Colab. Tested on Python 3.12.14; a CPU is sufficient.

```bash
python -m pip install -r requirements.txt
```

Tested versions: numpy 2.3.5, pandas 2.2.3, scipy 1.17.0, scikit-learn 1.8.0, matplotlib 3.10.8, seaborn 0.13.2, xlrd 2.0.1, joblib 1.5.3, ipykernel 7.4.0. These match `requirements.txt`. Matplotlib must be at least 3.9 (`tick_labels=` is used). Install JupyterLab separately if you need a local interface.

## 2. Run the full notebook

1. Clone or download this repository.
2. Download the dataset from the Google Drive folder in `data/links.txt`.
3. Place `data.zip` in the **repo root**, next to the notebook. If `data.zip` is already extracted, keep one copy of the recordings anywhere under the repo.
4. Open `Finaldraft_IT1244.ipynb` from the repo root. In Colab, upload the notebook, `data/subject_metadata.xls`, `data.zip` and `requirements.txt`, then run `!pip install -r requirements.txt` and restart if prompted.
5. Choose **Restart Kernel / Session and Run All**.

The notebook searches subfolders recursively for the metadata and walk files, and extracts `data.zip` automatically if no walk files are found. Keep only one extracted copy of the recordings: extra copies duplicate subjects and stop execution.

| Steps | Content |
|---|---|
| 0–13 | PD classification |
| 14–22 | Severity prediction |
| 23 | Reloads saved models and checks results |

**Expected output:** 306 walk files, 165 reference subjects and two final `PASS` messages. The validation run took 91 seconds on a CPU; nested searches may take longer on other systems.

A full run writes fresh CSVs, figures and models into the working folder (the repo root) and does not modify the packaged copies in `models/`. Outputs should reproduce with the same inputs, versions and seed (42); compare them before replacing any packaged files.

## 3. Load saved models without retraining

The example uses `results/baseline_dataset.csv`, a feature table produced by the notebook. Raw 19-column walk files cannot be passed directly to the saved models; rebuild the table with Steps 0–5 if needed. Run from the repo root.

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

Expected M4 output: **Accuracy 0.909, AUC 0.962** on 33 held-out participants (labels: 0 = control, 1 = PD). A full run of Step 23 reproduces all Table 2 metrics for all five classifiers.

For severity models, load the relevant `.joblib` dictionary and call `saved["model"].predict(df[saved["features"]])` on PD rows. Map H&Y codes through `saved["code_to_stage"]`. These are fitted-model predictions, not CV estimates.

## 4. Report figures and their sources

CSVs are in `results/` and PNGs in `figures/` after a full run. A1 and A4 are separately prepared charts, not saved notebook PNGs.

| Report figure | Source / notebook location |
|---|---|
| A1 Age distribution | `baseline_dataset.csv` (age and label; one reference walk per participant) |
| A2 RFE curve | `fig1_choose_k.png`, `rfe_feature_counts.csv` (Step 10) |
| A3 M4 feature distributions | `fig_task1_features_by_group.png` (Step 10) |
| A4 Train/test split | Step 7 counts and `task1_models.joblib` subject IDs: train 74 PD / 58 controls, test 19 PD / 14 controls |
| A5 / Table 1 Classification summary | `table1_cv.csv`, `table2_test.csv` (Steps 11–12) |
| A6 Severity distributions | `fig7_severity_distributions.png` (Step 14) |
| B1 Severity by study | `fig8_severity_by_study.png` (Step 14) |
| B2 UPDRSM comparisons | `task2_updrsm_cv.csv` (Step 16). The report screenshot is from an older run; refresh from this CSV |
| B3 H&Y configuration comparison | `task2_hy_cv.csv` (Step 19, mean fold metrics). Report text uses pooled out-of-fold metrics from Step 20 |
| B4 Same-participant target comparison | `severity_target_comparison.csv` (Step 22) |
| C Project pipeline | `IT1244_Project_Pipeline.png` (editable SVG also included); prepared separately from the notebook |

Other evidence: `task2_leave_one_study_out.csv`, `fig9_ridge_interpretation.png`, `fig10_hy_confusion.png`, `fig11_updrsm_study_errors.png`. `previous_work_comparison.csv` is produced between Steps 22 and 23.

## 5. Reproducibility and troubleshooting

- Use the stored feature order and preprocessing; seed is 42.
- M4 CV is exploratory, and H&Y selection uses the reported CV results.
- Saved severity predictions are not out-of-fold estimates.
- Missing inputs: check file names and the working folder. Steps 0–5 rebuild `baseline_dataset.csv`.
- Reading `.xls` requires `xlrd`.
- Duplicate-subject errors usually mean more than one extracted copy of the recordings exists.

## Authors

Chin Yung Xuen, Tiu Xin Yun, Tai Qi Xuan, Justin Ho Junting. National University of Singapore.
