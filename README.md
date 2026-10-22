# Commodity Return Prediction with LSTM

A practice project exploring LSTM models for commodity return prediction using a Kaggle dataset.

## Project Overview

The project explores the following approaches:

- **Direct prediction:** use historical market features to predict target returns directly with an LSTM.
- **Feature-based prediction:** use an LSTM to predict future features, then construct target returns from those predictions.
- **LSTM + MLP ensemble:** combine LSTM and MLP feature forecasts using a weighted average, then construct target returns from the combined forecasts. Compare the ensemble with the standalone LSTM.

# Evaluation
Prediction accuracy is assessed using MSE, RMSE, and MAE. The median ratio of predicted to actual target standard deviations is also reported to assess how closely the predictions match the volatility of actual returns.

# Reference
Kaggle: [MITSUI&CO. Commodity Prediction Challenge](https://www.kaggle.com/competitions/mitsui-commodity-prediction-challenge/overview)