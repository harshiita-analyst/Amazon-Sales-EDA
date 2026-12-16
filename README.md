📦 Amazon Sales Analysis — Exploratory Data Analysis (EDA)
![GitHub Repo](https://img.shields.io/badge/GitHub-Amazon--Sales--EDA-blue?style=for-the-badge&logo=github)
![Python](https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0?style=for-the-badge)
📌 Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on an Amazon Sales dataset containing over 121,000+ processed order records. The goal of this analysis is to uncover actionable business insights regarding product category performance, size preferences, fulfillment dynamics, temporal sales trends, and geographic revenue distribution.
---
🛠️ Tech Stack & Libraries Used
Python 3
Pandas & NumPy: Data loading, cleaning, manipulation, and feature engineering.
Matplotlib & Seaborn: Data visualization (bar plots, line charts, pie/donut charts, histograms, and heatmaps).
---
🔄 Data Pipeline & Methodology
1. Data Loading & Inspection
Loaded the raw dataset directly via Google Sheets CSV export.
Inspected dataset dimensions, data types (`df.info()`), summary statistics (`df.describe()`), and sample records.
2. Data Cleaning & Preprocessing
Dropped Unnecessary Columns: Removed irrelevant columns (`index`, `New`, `PendingS`).
Handled Missing Values:
Imputed missing values in the `fulfilled-by` column with `'Others'`.
Dropped remaining records with missing values in critical fields (`currency`, `Amount`, etc.), resulting in 121,143 clean records.
Text Standardization: Converted all string/object columns to uppercase to ensure consistency during grouping and aggregation.
Feature Engineering: Converted the `Date` column to `datetime` format and extracted granular time features:
`Day_Name`
`Month_Name`
`Year`
`Qtr` (Quarter)
3. Exploratory Data Analysis (EDA)
Univariate Analysis: Examined frequency distributions of categorical features and histograms for numerical features (`Qty`, `Amount`).
Correlation Analysis: Evaluated relationships between `Qty`, `Amount`, and `B2B` transactions using a correlation heatmap.
Bivariate Analysis:
Analyzed total quantity and revenue across different product categories, fulfillment methods, and shipping service levels (`Expedited` vs. `Standard`).
Tracked daily order counts, sales revenue, and item quantities over time.
Multivariate Analysis:
Explored revenue trends across `Month_Name` segmented by `Day_Name`.
Created a Category vs. Size pivot table and heatmap to pinpoint exact revenue drivers.
Identified the Top 20 States by Total Revenue (`ship-state`).
---
📊 Key Insights & Findings
Overall Sales Metrics:
Total Clean Orders: 121,143
Average Order Amount: ~₹648.58 INR
Average Quantity per Line Item: ~0.96
Apparel Dominance & Size Trends:
Top revenue-generating categories are T-SHIRT, SHIRT, BLAZZER, and TROUSERS.
Sizes L, M, S, XL, XXL, and 3XL consistently drive the highest sales. Notably, M-size T-Shirts alone generated over ₹7.30M INR, and L-size Shirts generated over ₹3.72M INR.
Niche categories (`PERFUME`, `SHOES`, `WALLET`, `WATCH`) contribute a smaller share of overall revenue.
B2B vs. B2C Impact:
`B2B` orders show negligible linear correlation with both Quantity (`0.014`) and Amount (`0.016`), indicating that B2C retail drives the core volume of this dataset.
Logistics & Fulfillment:
Visualized revenue splits between Amazon vs. Merchant fulfillment and Expedited vs. Standard shipping to evaluate operational efficiency.
---
💡 Strategic Recommendations
Inventory Prioritization: Focus stock allocation and marketing budgets on high-performing apparel categories (`T-SHIRT`, `SHIRT`, `BLAZZER`) in core sizes (`M`, `L`, `XL`).
Seasonal & Peak-Day Campaigns: Leverage daily and monthly trend insights to run targeted promotions during peak order days.
B2B Growth Strategy: Re-evaluate B2B pricing, bulk discounts, or outreach strategies to increase B2B order volume and average order value.
Source Data Governance: Improve data capture pipelines to minimize null entries in critical financial columns like `Amount` and `currency`.
---
🚀 How to Run This Project
Clone the repository:
```bash
   git clone https://github.com/harshiita-analyst/Amazon-Sales-EDA.git
   cd Amazon-Sales-EDA
   ```
Install required dependencies:
```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
Launch the Jupyter Notebook:
```bash
   jupyter notebook
   ```
Open the `.ipynb` file in your browser and run the cells sequentially.
---
👩‍💻 Author
Harshita  
GitHub: @harshiita-analyst
