# Tesla's Decade of Growth — A Data Story (2015–2025)

## Project Overview

Tesla's growth over the last decade represents one of the most remarkable transformations in the automotive industry. This project analyzes Tesla's quarterly production and delivery data from 2015 to 2025 to understand growth patterns, delivery trends, operational efficiency, and future demand forecasting.

The analysis combines Exploratory Data Analysis (EDA), Feature Engineering, Machine Learning, and Forecasting techniques to uncover key business insights and predict future vehicle deliveries.

---

## Business Questions

This project aims to answer the following questions:

* When did Tesla experience its fastest growth?
* Has Tesla's growth started to plateau?
* Are there seasonal patterns in vehicle deliveries?
* Which operational and market factors influence deliveries the most?
* Can future deliveries be predicted accurately using historical data?

---

## Dataset Information

The dataset contains Tesla quarterly operational data from 2015 to 2025, including:

* Estimated Deliveries
* Production Units
* Average Vehicle Price
* Battery Capacity
* Vehicle Range
* CO₂ Saved
* Charging Stations
* Region
* Vehicle Model
* Source Type
* Year and Month

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

### Machine Learning Models

* Linear Regression
* Ridge Regression
* Lasso Regression

---

## Project Workflow

### 1. Data Exploration

Performed:

* Dataset inspection
* Missing value analysis
* Duplicate detection
* Statistical summaries
* Outlier detection using IQR method
* Correlation analysis

### 2. Exploratory Data Analysis

Created visualizations for:

* Yearly Tesla deliveries
* Yearly production growth
* Production vs Deliveries comparison
* Delivery distribution
* Region-wise deliveries
* Model-wise sales
* Revenue trends
* Average pricing by model
* CO₂ savings trends

---

## Feature Engineering

Several predictive features were created:

### Time-Based Features

* Quarter

### Lag Features

* Lag_1
* Lag_2

### Rolling Statistics

* Rolling_Mean_3
* Rolling_Std_3

### Operational Features

* Inventory
* Efficiency
* Growth Percentage

These features help capture historical delivery behavior and operational performance.

---

## Machine Learning Pipeline

### Data Preparation

* Label Encoding for categorical variables
* Chronological train-test split (80%-20%)
* Feature scaling using StandardScaler

### Models Trained

#### Linear Regression

Baseline predictive model.

#### Ridge Regression

Uses L2 regularization to reduce overfitting.

#### Lasso Regression

Uses L1 regularization and performs feature selection.

---

## Model Evaluation Metrics

The following metrics were used:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

Models were compared to identify the most effective forecasting approach.

---

## Key Findings

### Tesla Growth Trend

* Deliveries increased significantly between 2015 and 2025.
* Production expanded alongside demand growth.
* Tesla successfully scaled manufacturing capacity to support market expansion.

### Production vs Deliveries

* Strong relationship observed between production and deliveries.
* Indicates effective inventory management and operational efficiency.

### Infrastructure Impact

* Charging station growth positively correlates with vehicle deliveries.
* Infrastructure expansion appears to support market adoption.

### Environmental Impact

* CO₂ savings increased consistently over time.
* Highlights Tesla's contribution to sustainable transportation.

### Demand Drivers

The most influential factors for predicting deliveries were:

* Lag_1 Deliveries
* Lag_2 Deliveries
* Rolling Mean
* Production Units
* Charging Stations

Historical demand patterns proved to be the strongest predictors.

---

## Forecasting Future Deliveries

A forecasting model was developed using historical trends and engineered features.

Forecasts were generated for the next four quarters using:

* Lag features
* Rolling statistics
* Historical operational indicators

The results indicate continued demand growth based on recent historical performance.

---

## Business Recommendations

### Expand Charging Infrastructure

Continue investing in charging networks in high-growth regions to support increasing EV adoption.

### Optimize Production Planning

Align manufacturing capacity with forecasted demand to minimize inventory risk.

### Focus on High-Demand Models

Allocate resources toward vehicle models with stronger delivery performance.

### Improve Battery Technology

Enhancing battery range and efficiency can further strengthen market competitiveness.

### Use Predictive Analytics

Leverage forecasting models for:

* Production planning
* Inventory management
* Demand forecasting
* Strategic expansion decisions

---

## Project Structure

```text
Assignment_2/
│
├── data/
│   └── tesla_deliveries_dataset_2015_2025.csv
│
├── notebooks/
│   └── Production.ipynb
│
├── images/
│   └── visualizations
│
├── README.md
│
└── requirements.txt
```

---

## Future Improvements

* Implement advanced forecasting models such as XGBoost and Random Forest.
* Apply ARIMA and Prophet for time-series forecasting.
* Build an interactive dashboard using Streamlit or Power BI.
* Incorporate external factors such as fuel prices, inflation, and EV incentives.

---

## Conclusion

Tesla's journey from a niche EV manufacturer to a global automotive leader is reflected clearly in its production and delivery data. The analysis demonstrates strong long-term growth, close alignment between production and deliveries, and the importance of historical demand patterns in forecasting future performance.

The project shows how data analytics and machine learning can provide valuable insights for operational planning, strategic decision-making, and demand forecasting in the rapidly evolving electric vehicle industry.
