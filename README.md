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

## Introduction

The cleaned data cover 5,878 customers from December 2009 to December 2011. 
K-means on RFM features yields two segments. The "Champions" segment includes 
35.2% of calibration customers and accounts for 82.4% of their holdout revenue. 
BG/NBD + Gamma-Gamma shows lower RMSE than the machine learning approach, but a 
simple run-rate baseline has slightly lower RMSE than both.

## Repository

All code and results are in the folder [`clv_project_repo`](clv_project_repo):
- [Notebook (Stages 1-5)](clv_project_repo/notebooks/research_data.ipynb)
- [Figures](clv_project_repo/outputs/figures)
- [Tables](clv_project_repo/outputs/tables)
- [Detailed README](clv_project_repo/README.md): how to run, assumptions and limitations

Random seed: 42 in every stage.
