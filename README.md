# 📊 PrimeTrade.ai Data Science Hiring Assignment

## Trader Behavior Analysis Using Bitcoin Fear & Greed Index

### Author
**Name:** Your Name  
**Role:** Data Science Candidate

---

# Project Overview

This project investigates the relationship between **Bitcoin market sentiment** and **trader performance** using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The objective is to identify patterns in trader behavior under different market conditions and generate actionable insights that can support better trading and risk management decisions.

---

# Problem Statement

Market sentiment is one of the major drivers of financial markets. During periods of fear, traders often become risk-averse, whereas greed may encourage more aggressive trading behavior.

This project aims to answer questions such as:

- Does market sentiment influence trader profitability?
- Which market condition produces the highest trading activity?
- How do traders behave during Fear and Greed?
- Which cryptocurrencies generate the highest profits?
- Is there a statistically significant difference in trader performance across sentiment categories?

---

# Dataset Information

## 1. Bitcoin Fear & Greed Index

Contains daily market sentiment.

**Features**

- Date
- Fear & Greed Value
- Classification
    - Extreme Fear
    - Fear
    - Neutral
    - Greed
    - Extreme Greed

---

## 2. Historical Hyperliquid Trading Data

Contains historical trade execution details.

Important columns include:

- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side (Buy/Sell)
- Timestamp
- Closed PnL
- Fee
- Trade ID

---

# Project Workflow

The project was completed using the following pipeline:

```
Data Collection
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Dataset Merging
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Statistical Analysis
        │
        ▼
Business Insights
        │
        ▼
Recommendations
```

---

# Data Preprocessing

The following preprocessing steps were performed:

- Loaded both datasets using Pandas
- Converted timestamps into datetime format
- Extracted trading dates
- Converted sentiment dates into datetime
- Merged both datasets using Trade_Date
- Checked for missing values
- Removed duplicate records where required
- Verified data types
- Prepared data for analysis

---

# Exploratory Data Analysis

The following analyses were performed:

- Distribution of Market Sentiment
- Average Closed PnL by Sentiment
- Closed PnL Distribution
- Win Rate Analysis
- Buy vs Sell Analysis
- Trading Volume Analysis
- Top Profitable Coins
- Top Profitable Traders
- Trade Size Analysis
- Hourly Trading Activity
- Correlation Heatmap
- Statistical Hypothesis Testing

---

# Statistical Analysis

A two-sample t-test was performed to compare trader profitability during **Fear** and **Greed** market conditions.

**Result**

- T-Statistic = 1.8847
- P-Value = 0.0595

Since the p-value is greater than 0.05, the analysis indicates that there is **no statistically significant difference** in average Closed PnL between Fear and Greed market conditions at the 95% confidence level.

---

# Key Insights

- Market sentiment influences trader participation.
- Fear generated the highest trading activity in the dataset.
- Trading behavior changes across different market conditions.
- Profitability varies across sentiment categories.
- A small number of traders contribute a significant portion of total profits.
- Cryptocurrency performance differs across market sentiment.

---

# Business Recommendations

Based on the analysis:

- Integrate market sentiment into trading strategies.
- Apply stronger risk controls during Extreme Greed.
- Monitor trader behavior during volatile market conditions.
- Combine sentiment indicators with quantitative trading signals.
- Continuously evaluate trader performance under changing market environments.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

# Project Structure

```
PrimeTrade_DataScience_Assignment/
│
├── data/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
│   └── merged_data.csv
│
├── notebooks/
│   └── PrimeTrade_Assignment.ipynb
│
├── images/
│
├── report/
│
├── README.md
│
└── requirements.txt
```

---

# How to Run

### Clone the repository

```bash
git clone <repository-url>
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
notebooks/PrimeTrade_Assignment.ipynb
```

Run all cells sequentially.

---

# Conclusion

This project demonstrates a complete data science workflow, including data preprocessing, feature engineering, exploratory data analysis, statistical testing, and business insight generation.

The findings highlight how market sentiment relates to trader behavior and provide a foundation for developing sentiment-aware trading and risk management strategies.

---

**Thank you for reviewing my submission.**