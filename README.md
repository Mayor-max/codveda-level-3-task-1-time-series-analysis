# 📈 Time Series Analysis and Forecasting using ARIMA

## 📌 Project Overview

This project was completed as part of the **Codveda Technologies Data Science Internship (Level 3 – Task 1)**.

The objective was to perform an end-to-end **Time Series Analysis** on an oil sales dataset by exploring historical sales patterns, decomposing the series into its components, applying smoothing techniques, building an ARIMA forecasting model, and evaluating its predictive performance.

---

## 🎯 Objectives

- Perform exploratory analysis on time-series data.
- Convert the dataset into a monthly time series.
- Visualize monthly sales trends.
- Decompose the time series into:
  - Trend
  - Seasonality
  - Residual components
- Apply Moving Average smoothing.
- Apply Exponential Smoothing.
- Test stationarity using the Augmented Dickey-Fuller (ADF) Test.
- Build an ARIMA forecasting model.
- Forecast future monthly sales.
- Evaluate forecasting performance using Root Mean Squared Error (RMSE).

---

## 🗂 Dataset

The dataset contains historical oil sales transactions collected across multiple cities, stores, manufacturers, and product categories.

### Features

- City
- Store Name
- Manufacturer
- Brand
- Product Class
- Product Size
- SKU
- Price Bracket
- Year
- Month
- Value Sales
- Volume Sales
- Average Price

For time-series modelling, the data was aggregated into **monthly total value sales**.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook

---

## 📊 Methodology

The project followed a complete time-series forecasting workflow:

1. Data Loading and Inspection
2. Data Cleaning
3. Datetime Conversion
4. Monthly Sales Aggregation
5. Time Series Visualization
6. Time Series Decomposition
7. Moving Average Smoothing
8. Exponential Smoothing
9. Stationarity Testing using the ADF Test
10. First-Order Differencing
11. ARIMA Model Development
12. Forecast Generation
13. Model Evaluation using RMSE

---

## 📈 Results

### Time Series Decomposition

The monthly sales series was decomposed into:

- Trend
- Seasonal Component
- Residual Component

The decomposition revealed noticeable trend changes and recurring seasonal fluctuations.

### Stationarity Test

The original series was found to be **non-stationary** using the Augmented Dickey-Fuller (ADF) test.

After first-order differencing, the series became stationary and suitable for ARIMA modelling.

### Forecasting Model

An **ARIMA(1,1,1)** model was developed for forecasting monthly value sales.

### Model Performance

**Root Mean Squared Error (RMSE):**

```text
8000.93
```

The model captured the overall level of monthly sales but was less effective at predicting sudden fluctuations due to the limited historical observations and variability in the data.

---

## 📂 Project Structure

```

Level-3-Task-1-Time-Series-Analysis/
│
├── data/
│ └── oil_sales_assignment_dataset.csv
│
├── notebooks/
│ └── Time-Series-Analysis.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
