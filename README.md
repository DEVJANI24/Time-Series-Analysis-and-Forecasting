# 📈 Stock Price Forecasting – TCS (Tata Consultancy Services)

This project predicts the stock prices of **TCS (Tata Consultancy Services)** using multiple **time series forecasting techniques**.  
The notebook compares the performance of **ARIMA, SARIMA, Prophet, and LSTM** models on real stock market data.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Models Implemented](#models-implemented)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 🔎 Overview
Stock market prediction is one of the most challenging tasks due to high volatility.  
This project demonstrates:
- Downloading stock data using **Yahoo Finance API**  
- Preprocessing and visualization of closing prices  
- Forecasting future prices with different models  
- Comparing model performance using **RMSE**  

---

## 📊 Dataset
- **Ticker:** `TCS.NS` (Tata Consultancy Services, NSE India)  
- **Period:** 2015-01-01 to 2025-01-01  
- **Data Source:** [Yahoo Finance](https://finance.yahoo.com/)  
- **Column Used:** `Close` (daily closing price)  

---

## 🤖 Models Implemented
1. **ARIMA (AutoRegressive Integrated Moving Average)**  
   - Captures short-term trends  
2. **SARIMA (Seasonal ARIMA)**  
   - Handles yearly seasonality in stock data  
3. **Facebook Prophet**  
   - Flexible model for daily seasonality and holidays  
4. **LSTM (Long Short-Term Memory)**  
   - Deep learning model for sequential data  

---

## ✨ Features
- Automatic stock data download via `yfinance`  
- Preprocessing (date formatting, scaling)  
- Train-test split (80/20)  
- Forecast visualization for each model  
- Performance evaluation using RMSE  
- Final comparison plot of all models  

---

## 🛠 Technologies Used
- **Python**  
- **Jupyter Notebook**  
- **Libraries:**  
  - `pandas`, `numpy` (data handling)  
  - `matplotlib`, `seaborn` (visualization)  
  - `statsmodels` (ARIMA, SARIMA)  
  - `prophet` (Prophet model)  
  - `scikit-learn` (metrics, scaling)  
  - `tensorflow.keras` (LSTM deep learning)  
  - `yfinance` (stock market data)  

## Usage
 - jupyter notebook
 - updated.ipynb

## Results

-Each model was trained and evaluated using RMSE.
Example RMSE values (your output may vary):

**ARIMA RMSE** : ~668.96

**SARIMA RMSE** : ~380.92

**Prophet RMSE** : ~672.33

**LSTM RMSE** : ~1658.28

📊 The final comparison plot shows actual stock prices vs. predictions of all models.

## Future Improvements

  - Hyperparameter tuning for all models
  - Try advanced models (XGBoost, Transformer-based forecasting)
  - Deploy model as a Streamlit / Flask web app
  - Compare performance on multiple stocks

## Author
**Dev Jani** 
BSc Computer Science, VNSGU University
