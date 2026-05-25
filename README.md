# 📊 E-Commerce Exploratory Data Analysis (EDA)

A professional, portfolio-grade EDA project analyzing an E-Commerce Sales & Orders dataset to uncover patterns, trends, correlations, and actionable business insights using Python and leading data visualization libraries.

---

## 📌 Project Overview

This notebook performs a deep-dive exploration into cleaned e-commerce transaction data. The goal is to move beyond raw numbers and translate data patterns into **real business recommendations** — from identifying top-selling product segments to detecting high-value wholesale customers.

**Input Dataset:** `cleaned_ecommerce_dataset.xlsx`

> ⚠️ This project builds on the [E-Commerce Data Cleaning notebook](../ecommerce_data_cleaning.ipynb). Run that notebook first to generate the cleaned input file.

---

## 🔄 Analysis Workflow

| Step | Section | Description |
|------|---------|-------------|
| 1 | **Executive Summary** | Problem statement, methodology overview, and key findings |
| 2 | **Load & Inspect** | Dataset shape, column types, memory usage, and summary statistics |
| 3 | **Univariate Analysis** | Distributions, skewness, mean/median/mode, histograms & boxplots |
| 4 | **Categorical Analysis** | Frequency distributions of Product, PaymentMethod, OrderStatus, ReferralSource |
| 5 | **Outlier Detection** | IQR-based outlier identification across all numerical columns |
| 6 | **Bivariate & Multivariate Analysis** | Correlation heatmap, pairplot, revenue breakdown by category |
| 7 | **Trend Analysis** | Monthly sales trends, peak periods, and seasonal behavior |
| 8 | **Business Insights** | Final executive summary with 5 actionable recommendations |

---

## 📈 Key Analytical Techniques

- **Univariate Analysis** — Histograms + KDE plots, boxplots, descriptive statistics (mean, median, mode, skewness, std)
- **Outlier Detection** — Interquartile Range (IQR) method with lower/upper bounds
- **Correlation Analysis** — Heatmap of numerical feature relationships
- **Pairplot** — Pairwise scatter plots across all numerical features
- **Revenue Segmentation** — `TotalPrice` distribution across categorical groups via boxplots
- **Time Series Aggregation** — Monthly resampling of revenue to detect seasonality

---

## 💡 Business Recommendations

Based on the EDA findings, the notebook derives five strategic recommendations:

1. **Best-Performing Segments** — Redirect marketing budget toward highest-grossing product categories
2. **Payment Optimization** — Promote payment methods that correlate with higher transaction values
3. **Wholesale Strategy** — Establish a VIP/B2B program targeting bulk-order outliers
4. **Seasonal Preparation** — Stock inventory and scale support ahead of identified peak periods
5. **Operational Anomalies** — Investigate return-related anomalies to minimize refund rates

---

## 🛠️ Technologies Used

- **Python 3**
- **Pandas** — data manipulation and aggregation
- **NumPy** — numerical computations
- **Matplotlib** — base plotting and figure configuration
- **Seaborn** — statistical data visualization
- **OpenPyXL** — reading Excel files

---

## 📁 File Structure

```
📦 project/
├── ecommerce_data_cleaning.ipynb       ← Step 1: Data Cleaning
├── ECommerce_EDA_Portfolio_Project.ipynb  ← Step 2: EDA (this notebook)
├── E-Commerce Sales & Orders.xlsx      ← Raw input dataset
├── cleaned_ecommerce_dataset.xlsx      ← Cleaned dataset (output of Step 1)
└── README.md
```

---

## 🚀 Getting Started

1. Make sure `cleaned_ecommerce_dataset.xlsx` exists (run the data cleaning notebook first)
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```
3. Open `ECommerce_EDA_Portfolio_Project.ipynb` and run all cells

---

## 👤 Author

**Ahmed Salah**
