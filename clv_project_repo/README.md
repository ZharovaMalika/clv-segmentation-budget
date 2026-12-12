# Customer Segmentation and CLV Prediction for Marketing Budget Optimization in SMEs

Workflow on the public **Online Retail II** dataset (UCI Machine Learning Repository):
data preparation, RFM + K-means segmentation, CLV prediction with BG/NBD + Gamma-Gamma and with
Random Forest / XGBoost, and budget allocation scenarios. No new algorithm is proposed; the contribution
is the complete workflow, the comparison of the two CLV approaches, and the scenario analysis.

## Structure
```
notebooks/research_data.ipynb   all five stages in one notebook (run top to bottom)
outputs/figures/                figures, PNG, 300 dpi
outputs/tables/                 tables, CSV
requirements.txt
```

## Stages
| Stage | Content | Author |
|---|---|---|
| 1 | Data preparation, cleaning log, calibration/holdout split | Zharova Malika |
| 2 | RFM, K-means, choice of k, segment profiles | Zharova Malika |
| 3 | BG/NBD + Gamma-Gamma, error metrics | Tokanaeva Aisana |
| 4 | Random Forest / XGBoost with cross-validation, same metrics | Tokanaeva Aisana |
| 5 | Budget allocation: equal, proportional to CLV, linear programming | Tokanaeva Aisana, Zharova Malika |

## How to run
1. Download `online_retail_II.xlsx` from the UCI repository (Online Retail II) and put it where the notebook can read it
   (in Colab: upload it when the loading cell asks; the file is not stored in this repository because of its size).
2. Open `notebooks/research_data.ipynb` in Google Colab and use *Runtime -> Restart session and run all*.
3. The notebook writes tables and figures to `OUT_DIR` (default `/content/outputs`). Copy them into `outputs/`.

## Reproducibility
- Random seed `42` in every stage.
- Holdout length: 6 months (`HOLDOUT_MONTHS` in Stage 1); cutoff date is saved in `split_params.csv`.
- All stages use the same `evaluate_predictions` function (Stages 3 and 4) so the CLV models are compared fairly.

## Assumptions and limitations
- The dataset has no campaign costs. Response rates, cost per contact and margin in Stage 5 are **assumptions**;
  results are scenario analysis, not a forecast.
- CLV is revenue-based and undiscounted; the validated horizon is the holdout length.
- Single dataset (one UK online retailer). See the "Notes and limitations" section at the end of the notebook.
