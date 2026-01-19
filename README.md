# Sales Forecasting & Demand Prediction Project

## Project Overview
This project performs **sales forecasting** using historical retail data and creates visualizations to aid business decision-making. It integrates **time-series analysis, machine learning, and visualization** to predict future sales trends.

## Dataset
- Source: Retail / Walmart-like sales dataset
- Columns:
  - `Store` – Store ID
  - `Dept` – Department ID
  - `Date` – Date of sales
  - `Weekly_Sales` – Sales amount (target variable)
  - `IsHoliday` – Indicator for holiday week

## Project Workflow

### 1. Data Cleaning & Preparation
- Converted `Date` column to datetime format
- Handled missing or inconsistent values
- Resampled data for monthly aggregation
- Renamed `Weekly_Sales` → `Sales` for simplicity

### 2. Exploratory Data Analysis (EDA)
- Trend plot of weekly sales
- Monthly sales seasonality plot
- Observed patterns for holidays vs normal weeks

### 3. Forecasting Model
- Model: **Prophet (Facebook Prophet)**
- Forecast: Next 30 days of sales
- Saved plots:
  - `trend_plot.png` – Weekly sales trend
  - `seasonality_plot.png` – Monthly seasonality
  - `forecast_plot.png` – Forecasted sales

### 4. Outputs
All generated plots are saved in the **`outputs/`** folder.

### 5. Insights & Recommendations
- Sales peak during holiday weeks  
- Certain departments underperform – requires promotions  
- Forecast helps inventory planning and stock optimization

## Project Structure

Sales_Forecasting_Project/
├── data/
│ └── sales_data.csv
├── notebook/
│ └── sales_forecasting.ipynb
├── outputs/
│ ├── trend_plot.png
│ ├── seasonality_plot.png
│ └── forecast_plot.png
├── README.md
└── requirements.txt

## Skills Learned
- Time Series Forecasting
- Prophet Model
- Data Cleaning & EDA
- Plotting & Visualization
- Business Insight Extraction
