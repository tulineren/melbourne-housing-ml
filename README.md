# Melbourne Housing - Machine Learning Project

BMM4111 term project: one dataset, three problems (classification, regression, clustering).

## Dataset
Melbourne Housing Snapshot (13,580 rows, 21 columns)
Source: https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot

The raw CSV is not included in this repository (see `.gitignore`).

## How to Run
1. Download `melb_data.csv` from the Kaggle link above.
2. Put it in `data/raw/melb_data.csv`.
3. Create the environment and install packages (tested with Python 3.13):
   ```
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
4. Run the notebooks in `notebooks/` in this order:
   - `01_veri_tanima.ipynb` - data exploration
   - `02_siniflandirma.ipynb` - classification (target: `Type`)
   - `03_regresyon.ipynb` - regression (target: `Price`)
   - `04_kumeleme.ipynb` - clustering (no target)

Figures are saved to `outputs/`. Random seed is fixed to 42 everywhere.

## Design Notes
- Train/test split is done first (80/20, stratified for classification).
- Imputation, scaling and encoding are inside scikit-learn Pipelines, so they are fitted only on training data (also inside each cross-validation fold).
- `Price` is not used as a feature in classification, `Type` is not used in regression, and neither is used in clustering.

## Results (summary)
| Task | Model | CV | Train | Test |
|---|---|---|---|---|
| Classification (macro F1) | Baseline | 0.274 | 0.274 | 0.274 |
| | Random Forest | 0.724 | 1.000 | 0.740 |
| | ANN (32) | 0.734 | 0.781 | 0.749 |
| Regression (RMSE) | Baseline | 640,490 | 641,525 | 630,259 |
| | Ridge | 395,195 | 394,284 | 373,501 |
| | Random Forest | 301,810 | 127,664 | 278,983 |
| Clustering | KMeans, k=3 | silhouette ~0.17 | | |