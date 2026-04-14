# Sales Trend & Time-Based Analysis

## 📌 Project Overview

This project focuses on analyzing sales data over time to identify patterns, trends, and key factors influencing performance. The goal is to understand how sales behave across different days and whether external factors like marketing spend have any noticeable impact.

---

## 📊 Dataset Description

The dataset contains:

* `date`: Daily timestamps for sales records
* `sales`: Sales value for each day
* `marketing_spend`: Amount spent on marketing
* `holiday`: Indicator for holiday (0 = No, 1 = Yes)

---

## 🧹 Data Preparation

* Converted `date` column to datetime format
* Extracted time-based features:

  * Day
  * Month
  * Weekday
  * Day name
* Handled missing values created by feature engineering using `.dropna()`

---

## ⚙️ Feature Engineering

### Time-Based Features

* `day`, `month`, `weekday`, `day_name` for temporal analysis

### Lag Feature

* `previous_day_sales`: Sales from the previous day using `.shift(1)`

### Rolling Feature

* `7_day_avg`: 7-day moving average using `.rolling(7).mean()` to smooth fluctuations and observe trends

---

## 📈 Analysis & Insights

### Correlation Analysis

* A weak negative correlation was observed between sales and marketing spend
* This suggests no clear linear relationship between marketing expenditure and sales performance in this dataset

---

### Weekday Sales Analysis

* Sales are higher on Monday, Tuesday, and Thursday
* Some days consistently underperform, indicating the need for deeper investigation into possible causes

---

### Sales Trend

* The 7-day moving average shows fluctuations without a clear upward or downward trend
* Sales appear inconsistent over time rather than following a steady pattern

---

## 💡 Business Insights

* Sales performance varies across different days of the week, suggesting opportunities for targeted strategies
* The lack of strong correlation between marketing spend and sales indicates that marketing efforts may not be effectively driving revenue
* Fluctuating trends highlight the need for more consistent planning and optimization strategies

---

## 🛠 Tools Used

* Python
* Pandas
* NumPy

---

## 🚀 Future Improvements

* Add visualizations for better trend understanding
* Perform deeper time-series analysis
* Build predictive models for sales forecasting using machine learning

---
