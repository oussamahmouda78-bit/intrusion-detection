# ML Intrusion Detection (NSL-KDD) — Benign vs Malicious  
**Oussama Hmouda**

A small, reproducible ML project where I trained baseline classifiers to detect network intrusions using the **NSL-KDD** dataset.  
The goal is simple: given a network connection record, predict whether it is **normal (benign)** or an **attack (malicious)**.

## Why I built this
- take a public dataset from raw files to a working model,
- build a clean preprocessing + training pipeline,
- evaluate correctly (not only accuracy),
- save results and artifacts so someone else can reproduce them.

## Dataset
I used **NSL-KDD** (a cleaned/improved version of KDD’99 that’s widely used in intrusion detection):
- **KDDTrain+**: training split  
- **KDDTest+**: test split (typically harder and not perfectly matched to the train distribution)

### Target used (binary)
NSL-KDD has many attack labels. I converted it to a binary problem:
- `normal` → **0 (benign)**
- any other label → **1 (malicious)**

## Approach (what I did and why)
### 1) Data loading & target creation
- load the train/test files,
- assign the official NSL-KDD column names,
- create `target` as a binary label (normal vs attack).

### 2) Preprocessing
NSL-KDD has both numeric and categorical features, so I used a `ColumnTransformer`:
- **missing values**  
  - numeric: median imputation  
  - categorical: most-frequent imputation  
- **scaling**: `StandardScaler` for numeric features (useful for linear models)
- **encoding**: `OneHotEncoder(handle_unknown="ignore")` for categorical features

This whole preprocessing step is inside the pipeline, so it’s applied consistently during training and evaluation.

### 3) Class imbalance (two strategies)
Intrusion datasets are often imbalanced. I handled this in two ways:
- **class weights** (`class_weight="balanced"`) where supported
- **resampling** using **RandomUnderSampler** (imblearn pipeline)

I also ran an explicit comparison:
- **Experiment 1:** baseline models (no resampling)  
- **Experiment 2:** same models + under-sampling  
and saved the comparison to `outputs/experiment_comparison.csv`.

### 4) Models trained (baselines)
I trained and compared:
- Logistic Regression  
- Gradient Boosting  
- Random Forest  

The goal was not “best possible score”, but a clean baseline comparison with proper evaluation.

## Evaluation (what I report)
I used a stratified validation split (from the training set) and then evaluated on the test set.
I report metrics focusing on the **malicious** class:
- Accuracy
- Precision (malicious)
- Recall (malicious)
- F1 (malicious)

I also generate and save a **confusion matrix** for KDDTest+.

### Cross-validation
To reduce the chance of overfitting to a single split, I ran:
- **3-fold Stratified Cross-Validation** on the training set  
and saved the summary to `outputs/cv_3fold_summary.csv`.

### Threshold tuning (why it matters here)
The default probability threshold is 0.5, but in intrusion detection, recall matters a lot (missing attacks is costly).  
So I tested multiple thresholds and selected a final threshold for the test evaluation.

My final chosen threshold for reporting is:
- **threshold = 0.25**

## Results
### Test set (KDDTest+) — threshold = 0.25
- Accuracy ≈ **0.8408**
- Malicious Precision ≈ **0.9681**
- Malicious Recall ≈ **0.7448**
- Malicious F1 ≈ **0.8419**

**Important note:**  
Cross-validation is on the training distribution, but **KDDTest+ is harder** (distribution shift / different attacks), so test performance is naturally lower.

### 3-fold CV (train set)
- Accuracy: **0.9972 ± 0.0005**
- Malicious Precision: **0.9985 ± 0.0001**
- Malicious Recall: **0.9955 ± 0.0012**
- Malicious F1: **0.9970 ± 0.0006**

## Feature importance (interpretability)
For the Random Forest model, I extracted feature importances and saved:
- `outputs/feature_importance.csv`
- `outputs/feature_importance.png` (top features)

This gives a simple interpretation of which engineered/encoded features the RF relied on most.

## Repository structure
- `notebooks/01_intrusion_ids.ipynb` — main notebook (end-to-end)
- `data/` — dataset storage (raw/processed, ignored from git)
- `outputs/` — saved artifacts:
  - `metrics.json` — metrics (test + CV + threshold)
  - `cv_3fold_summary.csv` — 3-fold CV summary
  - `experiment_comparison.csv` — baseline vs resampling comparison
  - `confusion_matrix_test.png` — confusion matrix on KDDTest+
  - `feature_importance.csv` — RF feature importance table
  - `feature_importance.png` — RF top feature importances plot
  - `model_bundle.joblib` — saved pipeline + chosen threshold

## How to run
```bash
python -m venv .venv
# Windows:
.\.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
