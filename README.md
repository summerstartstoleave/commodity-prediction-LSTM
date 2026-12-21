# Commodity Return Prediction with LSTM

A practice project exploring LSTM models for commodity return prediction using a Kaggle dataset.

# Project Overview

The project explores the following approaches:

- **Direct prediction:** use historical market features to predict target returns directly with an LSTM.
- **Feature-based prediction:** use an LSTM to predict future features, then construct target returns from those predictions.
- **LSTM + MLP ensemble:** combine LSTM and MLP feature forecasts using a weighted average, then construct target returns from the combined forecasts.

# Model Comparison

All models are evaluated on the same 32,165 valid test observations.

| Model | MSE | RMSE | MAE | Median Std Ratio | TS IC | CS Rank IC |
|---|---:|---:|---:|---:|---:|---:|
| Zero Baseline | 0.001022 | 0.031970 | 0.021141 | 0.000000 | N/A | N/A |
| Historical Mean Baseline | **0.001020** | **0.031942** | **0.021099** | 0.000000 | N/A | **0.063824** |
| Direct Target LSTM | 0.001077 | 0.032820 | 0.021832 | 0.219940 | -0.009275 | 0.039468 |
| Feature LSTM | 0.002744 | 0.052379 | 0.038469 | 1.109315 | -0.003815 | 0.014403 |
| LSTM + MLP | 0.002286 | 0.047814 | 0.034782 | **0.992766** | **0.000623** | -0.000121 |

# Conclusion

- **Direct vs. indirect prediction:** Direct prediction achieves lower forecasting errors and higher cross-sectional ranking performance but substantially underestimates return variability. Indirect prediction more closely matches observed return variability but incurs higher forecasting errors without demonstrating stronger predictive power.

- **Standalone vs. ensemble models:** Compared with the standalone Feature LSTM, the LSTM–MLP ensemble reduces MSE by 16.7% and improves the median standard deviation ratio from 1.109 to 0.993. However, cross-sectional ranking performance deteriorates, indicating that ensemble improvements are not consistent across evaluation metrics.

- **Complex models vs. naive baselines:** All neural network models exhibit higher forecasting errors than the naive baselines and near-zero TS IC values. The historical mean baseline achieves both the lowest forecasting errors and the highest CS Rank IC.

- **Overall findings:** Greater model complexity and closer alignment with observed return variability do not necessarily translate into better out-of-sample predictive performance.

# Reference
Kaggle: [MITSUI&CO. Commodity Prediction Challenge](https://www.kaggle.com/competitions/mitsui-commodity-prediction-challenge/overview)
