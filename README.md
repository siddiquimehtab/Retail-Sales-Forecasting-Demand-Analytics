# Retail Sales Forecasting & Demand Analytics

## Project Overview

This project focuses on forecasting retail sales using historical supermarket transaction data from Favorita stores in Ecuador. The goal was to build an end-to-end demand forecasting pipeline capable of identifying sales trends, seasonality, and key business drivers while comparing machine learning and statistical forecasting approaches.

---

# Business Problem

Retail businesses require accurate demand forecasting to optimize:

- Inventory management
- Supply chain planning
- Staffing allocation
- Promotional strategies
- Store operations

Poor forecasting can lead to:
- Stock shortages
- Excess inventory
- Revenue loss
- Operational inefficiencies

The objective of this project was to predict future daily sales using historical sales behavior and engineered time-series features.

---

# Dataset

### Source
[Kaggle - Store Sales Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)

### Files Used
- `train.csv`
- `stores.csv`
- `items.csv`
- `transactions.csv`
- `oil.csv`
- `holidays_events.csv`

### Dataset Characteristics
- 125M+ transaction rows
- Daily retail sales data
- Multiple stores and product categories
- Promotion and holiday information
- External economic indicators (oil prices)

---

# Project Workflow

## 1. Data Cleaning & Preprocessing

Performed:
- Datetime conversion
- Missing value analysis
- Missing date identification
- Holiday closure handling
- Time-series aggregation

### Key Finding
Discovered that missing dates were caused by Christmas store closures rather than missing data issues.

---

## 2. Exploratory Data Analysis (EDA)

Analyzed:
- Sales trends over time
- Weekly seasonality
- Monthly seasonality
- Weekend effects
- Holiday impacts

### Key Insights
- Sales peak during weekends
- December shows strongest demand
- Strong weekly purchasing patterns
- Holidays significantly affect sales behavior

---

# Feature Engineering

Advanced time-series features were created to improve forecasting performance.

## Calendar Features
- `day_of_week`
- `month`
- `is_weekend`
- `is_holiday_closure`

## Lag Features
- `lag_7`
- `lag_14`

## Rolling Statistics
- `rolling_mean_7`
- `rolling_std_7`

---

# Models Implemented

## 1. XGBoost Regressor

Machine learning forecasting model trained using engineered features.

### Performance
- **MAE: ~69,738** ✅ Best Model

### Key Findings
- Captured seasonality effectively
- Handled non-linear demand patterns
- Produced the best forecasting accuracy

---

## 2. Tuned XGBoost

Performed hyperparameter optimization using `RandomizedSearchCV`.

### Performance
- **MAE: ~74,446**

### Observation
- Slight overfitting observed
- Feature engineering contributed more than hyperparameter tuning

---

## 3. ARIMA

Traditional statistical time-series forecasting model.

### Performance
- **MAE: ~153,908**

### Observation
- Failed to capture demand spikes
- Produced overly smooth forecasts
- Underperformed compared to machine learning models

---

# Model Comparison

| Model | MAE |
|------|------|
| XGBoost | ~69,738 |
| Tuned XGBoost | ~74,446 |
| ARIMA | ~153,908 |

### Final Conclusion
The original XGBoost model significantly outperformed ARIMA and the tuned model because engineered lag and rolling features captured retail demand patterns effectively.

---

# Feature Importance Insights

Top sales drivers identified by the XGBoost model:

| Feature | Importance |
|------|------|
| lag_7 | 0.40 |
| rolling_mean_7 | 0.17 |
| is_holiday_closure | 0.13 |
| lag_14 | 0.13 |
| day_of_week | 0.09 |

### Business Insight
Customer demand was highly dependent on:
- Historical purchasing behavior
- Weekly seasonality
- Recent sales trends
- Holiday effects

---

# Power BI Dashboard

Built an interactive Power BI dashboard to visualize:

- Sales trends over time
- Actual vs predicted sales
- Weekly and monthly seasonality
- Model comparison
- Feature importance analysis

### Dashboard Pages
1. Overview Dashboard
2. Model Comparison
3. Seasonality Insights
4. Forecasting Insights

---

# Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Statsmodels
- Power BI

---

# Key Learnings

- Feature engineering plays a critical role in time-series forecasting
- Lag and rolling statistics significantly improve forecasting accuracy
- Machine learning models outperform traditional statistical models on complex retail datasets
- Business context is essential for interpreting anomalies and missing data

---

# Future Improvements

Potential next steps include:

- Store-level forecasting
- Product-category forecasting
- Promotion impact analysis
- Deep learning models (LSTM)
- Real-time forecasting dashboards

---

# Dashboard Preview

<img width="1517" height="851" alt="Screenshot 2026-05-08 202519" src="https://github.com/user-attachments/assets/d41aa9ea-bf38-47ad-a14d-997301b26fd2" />


---

# Author

### Mohd Mehtab Siddiqui
