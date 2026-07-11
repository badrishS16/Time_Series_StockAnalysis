# Time Series Analysis & Forecasting for Stock Market

An end-to-end **Data Science** project that forecasts stock prices using statistical time series forecasting techniques. This project analyzes historical stock market data of **Infosys Limited (INFY)** and compares multiple forecasting models including **ARIMA**, **SARIMA**, and **Facebook Prophet** to understand their effectiveness in predicting future stock prices.

---

# Table of Contents

- Project Overview
- Problem Statement
- Objectives
- Dataset
- Project Workflow
- Technologies Used
- Exploratory Data Analysis
- Time Series Concepts
- Forecasting Models
- Model Comparison
- Results
- Folder Structure
- Installation
- Usage
- Future Improvements
- Skills Demonstrated
- Screenshots
- Author

---

# Project Overview

Forecasting stock prices is one of the most challenging applications of Data Science because financial markets are highly dynamic, non-linear, and influenced by numerous external factors.

This project focuses on building a complete forecasting pipeline capable of:

- Collecting real-time stock market data
- Performing Exploratory Data Analysis (EDA)
- Understanding trends and seasonality
- Testing stationarity
- Building statistical forecasting models
- Comparing forecasting performance
- Visualizing predictions

The project uses **Infosys (INFY)** stock data obtained through the Yahoo Finance API.

---

# Problem Statement

Investors and analysts rely on historical stock data to estimate future market behavior. However, financial time series are noisy, non-stationary, and exhibit changing trends over time.

The objective of this project is to develop a robust forecasting pipeline capable of predicting future stock prices using multiple statistical forecasting techniques while evaluating the strengths and weaknesses of each approach.

---

# Objectives

- Collect historical stock market data
- Perform exploratory data analysis
- Identify trends and seasonality
- Understand stock price movement
- Test data stationarity
- Apply ARIMA model
- Apply SARIMA model
- Apply Prophet model
- Compare forecasting performance
- Visualize future predictions

---

# Dataset

Source:

Yahoo Finance API (`yfinance`)

Stock:

Infosys Limited (INFY)

Features include:

- Open
- High
- Low
- Close
- Adjusted Close
- Volume

---

# Project Workflow

```text
Yahoo Finance API
        │
        ▼
Historical Stock Data
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Trend Analysis
        │
        ▼
Stationarity Testing
        │
        ▼
Feature Visualization
        │
        ▼
Model Training
 ├── ARIMA
 ├── SARIMA
 └── Prophet
        │
        ▼
Forecast Generation
        │
        ▼
Performance Evaluation
        │
        ▼
Visualization
```

---

# Time Series Concepts Used

This project demonstrates several important concepts in Time Series Analysis.

## Trend

Long-term increase or decrease in stock prices.

---

## Seasonality

Repeating patterns that occur over fixed intervals.

---

## Stationarity

A stationary time series has constant statistical properties over time.

Most forecasting algorithms require stationary data.

---

## Differencing

Used to remove trends and convert non-stationary data into stationary data.

---

## Autocorrelation

Measures how previous stock prices influence future values.

---

# Exploratory Data Analysis

Performed:

- Closing Price Analysis
- Moving Average Visualization
- Daily Returns
- Distribution Analysis
- Rolling Mean
- Rolling Standard Deviation

These visualizations help understand market behaviour before model building.

---

# Forecasting Models

## ARIMA

AutoRegressive Integrated Moving Average

Suitable for:

- Stationary time series
- Short-term forecasting

Advantages

- Easy to interpret
- Strong baseline model

Limitations

- Cannot model seasonality directly

---

## SARIMA

Seasonal ARIMA

Improves ARIMA by modeling seasonal behaviour.

Advantages

- Handles seasonal trends
- Better forecasting accuracy

Limitations

- Parameter tuning is more complex

---

##  Facebook Prophet

Developed by Meta.

Designed for business forecasting.

Advantages

- Handles missing values
- Handles trend changes
- Works well with seasonal data
- Easy parameter tuning

---

# Model Comparison

| Model | Trend | Seasonality | Complexity |
|--------|---------|--------------|-------------|
| ARIMA | ✅ | ❌ | Medium |
| SARIMA | ✅ | ✅ | High |
| Prophet | ✅ | ✅ | Low |

---

# Results

The forecasting models successfully captured the historical movement of Infosys stock prices.

Key observations:

- ARIMA performed well for short-term predictions.
- SARIMA better captured seasonal fluctuations.
- Prophet produced smooth forecasts and required minimal preprocessing.

---

# Technologies Used

Programming

- Python

Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Prophet
- yfinance

Environment

- Jupyter Notebook

---

# Folder Structure

```
Time_Series_StockAnalysis

│── README.md

│── Time_Series_Analysis_and_Forecasting_for_Stock_Market.ipynb

│── images

│── requirements.txt
```

---

# Installation

Clone repository

```bash
git clone https://github.com/badrishS16/Time_Series_StockAnalysis.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Notebook

```bash
jupyter notebook
```

---

# Usage

Run the notebook sequentially.

The notebook will:

- Download stock data
- Perform EDA
- Train forecasting models
- Generate future predictions
- Plot forecasts

---

# Skills Demonstrated

✔ Data Collection

✔ Data Cleaning

✔ Exploratory Data Analysis

✔ Data Visualization

✔ Time Series Analysis

✔ Statistical Forecasting

✔ Model Evaluation

✔ Python Programming

✔ Financial Data Analysis

✔ Forecast Interpretation

---

# Future Improvements

- Add LSTM Forecasting
- Add GRU Models
- Add Transformer-based Forecasting
- Hyperparameter Optimization
- Model Deployment using FastAPI
- Interactive Dashboard using Streamlit
- AWS Deployment
- Docker Support
- CI/CD Pipeline

---

# Screenshots

- Stock Price Trend
<img width="976" height="446" alt="image" src="https://github.com/user-attachments/assets/e27ce8b1-4ada-4914-9cf2-49ac9c0c5346" />

<img width="957" height="660" alt="image" src="https://github.com/user-attachments/assets/ae69312a-3a27-406a-9dc2-4ea26ffe1bb6" />


---

# Author

**Badrish Semwal**

AI Engineer | Data Scientist | AWS Certified Developer

LinkedIn:
https://linkedin.com/in/badrishsemwal

GitHub:
https://github.com/badrishS16

---

## ⭐ If you found this project useful, consider giving it a star.
