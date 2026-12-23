# Commodity Return Prediction with LSTM

A practice project exploring LSTM models for commodity return prediction using a Kaggle dataset.

# Project Overview

This project investigates the impact of forecasting frameworks, model architectures, and training objectives on financial return prediction.

- **Direct prediction:** Use an LSTM to predict target returns directly from historical market features.

- **Indirect prediction:** Recursively forecast future market features and construct target returns from the predicted features using either LSTM or an LSTM–MLP ensemble. Three training approaches are compared:
  - **Feature Loss:** Optimize feature forecasts before constructing target returns.
  - **End-to-End (Target Loss):** Optimize final return predictions through differentiable feature forecasting and target construction.
  - **End-to-End (Joint Loss):** Jointly optimize feature forecasts and final return predictions using a combined loss function.

All models are evaluated against a historical mean baseline.


## Model Comparison

All models are evaluated on the same valid test observations.

| Model | MSE | RMSE | MAE | Median Std Ratio | TS IC | CS Rank IC |
|---|---:|---:|---:|---:|---:|---:|
| Historical Mean Baseline | **0.001020** | **0.031942** | **0.021099** | 0.000000 | N/A | **0.063824** |
| Direct Target LSTM | 0.001077 | 0.032820 | 0.021832 | 0.219940 | -0.009275 | 0.039468 |
| LSTM (Feature Loss) | 0.002744 | 0.052379 | 0.038469 | 1.109315 | -0.003815 | 0.014403 |
| LSTM + MLP (Feature Loss) | 0.002286 | 0.047814 | 0.034782 | **0.992766** | 0.000623 | -0.000121 |
| E2E LSTM (Target Loss) | 0.001184 | 0.034414 | 0.023789 | 0.279845 | 0.016820 | 0.013512 |
| E2E LSTM + MLP (Target Loss) | 0.001237 | 0.035177 | 0.024385 | 0.283697 | 0.008597 | 0.015474 |
| E2E LSTM (Joint Loss) | 0.001361 | 0.036888 | 0.025310 | 0.402712 | **0.045946** | 0.057719 |
| E2E LSTM + MLP (Joint Loss) | 0.001149 | 0.033897 | 0.022941 | 0.291266 | 0.003349 | 0.028404 |

## Conclusion

- **Direct vs. indirect prediction:** Under the same target loss, direct prediction achieves lower forecasting errors and higher cross-sectional ranking performance, while indirect prediction exhibits stronger time-series correlation.

- **Loss function comparison:** End-to-end training with target loss reduces MSE by 56.9% for LSTM and 45.9% for the LSTM–MLP ensemble relative to feature-loss training. When applied to LSTM, joint loss achieves the highest TS IC and CS Rank IC among neural network models, highlighting the trade-off between forecast accuracy and predictive information.

- **LSTM vs. LSTM–MLP ensemble:** The Ensemble modle reduces MSE by 16.7% under feature loss and 15.6% under joint loss, but increases MSE under target loss. Improvements in forecasting errors do not consistently translate into stronger predictive signals.

- **Complex models vs. baseline modle:** None of the neural network models outperforms the historical mean baseline in forecasting errors or cross-sectional ranking. Greater model complexity and closer alignment with observed return variability do not necessarily lead to better out-of-sample predictive performance.


# Reference
Kaggle: [MITSUI&CO. Commodity Prediction Challenge](https://www.kaggle.com/competitions/mitsui-commodity-prediction-challenge/overview)
