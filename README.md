# Earthquake Time Series Project

This repository contains the final submission materials for a time-series forecasting project completed as part of the final course evaluation.

## Problem Statement
This project addresses the problem statement provided in **TS Electricity.pdf** for the final course evaluation.

Objective:
- Model and forecast electricity usage using historical time-series data.
- Incorporate external regressors (temperature, humidity, wind speed, holiday effects) to improve forecast quality.
- Compare classical time-series methods and Prophet-based forecasting.

## Project Files
- `synthetic_electricity_usage_data.csv`: Dataset used for modeling and evaluation.
- `FinalTimeSeriesModel_ElectricityUsagePrediction.ipynb`: Final notebook containing preprocessing, EDA, modeling, diagnostics, and evaluation.
- `TS Electricity.pdf`: Original problem statement document.

## Methods Used
- Stationarity checks (ADF, KPSS)
- Decomposition and diagnostics
- SARIMAX with exogenous regressors
- Prophet with exogenous regressors
- Train/test split evaluation

## Final Results (from notebook)
- Prophet (improved daily model):
  - MAE: **297.52**
  - RMSE: **563.19**
  - R-squared: **0.8996**
- SARIMAX (daily model with exogenous regressors):
  - MAE: **270.91**
  - R-squared: approximately **0.90** (as discussed in notebook)
- Monthly model comparison:
  - Best SARIMAX reported: **SARIMAX(0,1,2)(0,1,2,12)**
  - Reported R-squared: **98.12%**
  - Prophet with exogenous variables: reported R-squared **97.97%**

## Conclusion
Both SARIMAX and Prophet performed strongly for electricity usage prediction when external drivers were included. Across experiments documented in the notebook, SARIMAX generally provided the best overall fit and diagnostics, especially in the final monthly modeling stage.

## Course Context
This work was completed as part of the final course evaluation.
