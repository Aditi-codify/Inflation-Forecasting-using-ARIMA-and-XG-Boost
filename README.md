# 📊 Inflation Forecasting in India using Machine Learning & ARIMA

## 🚀 Overview
This project focuses on forecasting **Year-on-Year (YoY) inflation in India** using historical CPI data (2014–2025) from MoSPI.

The study performs a **comparative analysis between multiple tree-based machine learning models and the traditional ARIMA model** to determine the most effective approach for time-series forecasting.

---

## 🧩 Problem Statement
Accurate inflation forecasting is critical for:
- Monetary policy decisions  
- Economic planning  
- Market stability  

This project aims to build a **robust, data-driven forecasting system** and identify the best-performing model.

---

## 📂 Dataset
- Source: MoSPI (Government of India)
- Type: Monthly CPI-based YoY inflation
- Duration: **2014 – 2025**
- Nature: Univariate time-series (enhanced with engineered features)

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Converted date column → datetime index  
- Chronological sorting  
- Time-based split:
  - Train: 2014–2023  
  - Test: 2024  

---

### 🔹 Feature Engineering
- Lag features: `lag_1 → lag_12`  
- Rolling statistics:
  - Rolling mean  
  - Rolling standard deviation  
- Temporal features:
  - Month, Quarter, Year  

---

## 🤖 Models Implemented

### 🌳 Tree-Based Machine Learning Models
- XGBoost  
- CatBoost  
- LightGBM  
- Random Forest  
- Extra Trees  
- Gradient Boosting  

### 📉 Statistical Model
- ARIMA (baseline model)

---

## 📊 Evaluation Metrics
- R² Score  
- MAE (Mean Absolute Error)  
- RMSE (Root Mean Squared Error)  

Time-series validation was strictly followed to avoid data leakage.

---

## 📈 Results

### 🏆 Best Model: XGBoost

| Model     | Test R² | RMSE   | MAE   |
|----------|--------|--------|-------|
| XGBoost  | 0.4072 | 0.5757 | 0.4833 |
| ARIMA    | -1.2572 | 1.1235 | 0.9191 |

👉 XGBoost significantly outperformed ARIMA.

---

## 🔍 Key Insights
- Tree-based models capture **non-linear inflation patterns**
- ARIMA struggles with:
  - Sudden shocks  
  - Non-linearity  
- Lag features were the most important predictors  
- Rolling statistics improved trend modeling  

---

## 🧠 Why XGBoost Worked Best
- Handles non-linear relationships  
- Built-in regularization  
- Works well on small datasets (~120 samples)  
- Provides feature importance (interpretability)  

---

## ⚠️ Challenges Faced
- Small dataset size  
- Avoiding overfitting  
- Time-series feature engineering  
- Hardware constraints during training  

---

## 📌 Future Work
- Add macroeconomic features (GDP, fuel prices, etc.)  
- Try hybrid models (ARIMA + XGBoost)  
- Explore LSTM / deep learning approaches  
- Add confidence intervals for predictions  

---

## 📊 Visualizations
- Actual vs Predicted plots  
- Model comparison graphs  
- Forecast trends till 2026  

---

## ▶️ How to Run

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
pip install -r requirements.txt
