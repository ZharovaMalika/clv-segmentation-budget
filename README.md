# Customer Segmentation and CLV Prediction for Marketing Budget Optimization in SMEs
## Problem Statement

Limited marketing budgets require choosing which customers to fund. Future 
customer value is unknown and must be predicted from past transactions. We test 
how BG/NBD + Gamma-Gamma and tree-based CLV predictions perform on a 6-month 
holdout, and how budget allocation strategies compare under assumed campaign 
costs and response rates.

**Scope:** one UK online retailer; budget results are scenarios, not forecasts.
Workflow on the public Online Retail II dataset (UCI Machine Learning Repository): data preparation,
RFM + K-means segmentation, CLV prediction (BG/NBD + Gamma-Gamma and Random Forest / XGBoost),
and budget allocation scenarios.

All code and results are in the folder [`clv_project_repo`](clv_project_repo):
- [Notebook (Stages 1-5)](clv_project_repo/notebooks/research_data.ipynb)
- [Figures](clv_project_repo/outputs/figures)
- [Tables](clv_project_repo/outputs/tables)
- [Detailed README](clv_project_repo/README.md): how to run, assumptions and limitations

Random seed: 42 in every stage.
