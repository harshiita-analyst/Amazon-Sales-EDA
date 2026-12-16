# Amazon Sales Exploratory Data Analysis (EDA)

An exploratory data analysis project examining Amazon sales data to uncover revenue drivers, product category and size performance, fulfillment and shipping dynamics, temporal trends, and regional sales patterns.

**Repository:** [harshiita-analyst/Amazon-Sales-EDA](https://github.com/harshiita-analyst/Amazon-Sales-EDA)  
**Notebook:** `EDA_Project_Amazon_Sales_Analysis.ipynb`

---

## Project Overview

This notebook walks through a structured EDA workflow on an Amazon sales dataset loaded directly from a CSV export link:

1. **Data Loading & Cleaning:** Drops redundant columns (`index`, `New`, `PendingS`), inspects and handles missing values (imputing `'Others'` in `fulfilled-by` and dropping remaining incomplete records), converts `Date` to datetime, engineers temporal features (`Day_Name`, `Month_Name`, `Year`, `Qtr`), and standardizes text columns to uppercase.
2. **Statistical & Correlation Analysis:** Generates summary statistics (`df.describe()`) and computes a correlation heatmap across `Qty`, `Amount`, and `B2B`.
3. **Univariate Analysis:** Reviews value counts and distributions for categorical (`object`) and numerical (`number`) columns.
4. **Bivariate Analysis:** Tracks daily order counts, sales amount, and quantity over time, alongside top-performing categories by quantity and revenue, fulfillment (`Fulfilment`) breakdown, shipping service levels (`ship-service-level`), and top 20 states by total revenue (`ship-state`).
5. **Multivariate Analysis:** Compares sales amounts across months and days of the week (`Month_Name`, `Day_Name`, `Amount`) and visualizes revenue across product `Category` and `Size` using a pivot table heatmap.

---

## Key Insights

* **Sales Volume & Order Value:**
  * **121,143** processed order records after cleaning.
  * Average transaction amount of approximately **INR 648.58** and average line-item quantity around **0.96**.
* **Category & Size Performance:**
  * Apparel leads revenue generation, with **T-SHIRT**, **SHIRT**, **BLAZZER**, and **TROUSERS** standing out as major contributors.
  * Core sizes (**L**, **M**, **S**, **XL**, **XXL**, **3XL**) consistently drive strong apparel sales—for example, `T-SHIRT` in size `M` accounts for **7,303,951.89 INR** and `SHIRT` in size `L` accounts for **3,729,620.17 INR**.
  * Niche categories such as **PERFUME**, **SHOES**, **WALLET**, and **WATCH** contribute smaller shares and often use single or free-size designations.
* **Fulfillment, Shipping & Geography:**
  * Evaluates revenue shares across fulfillment types and shipping service levels (`Expedited` vs. `Standard`), as well as revenue concentration across the top 20 shipping states.
* **Temporal & B2B Patterns:**
  * Date-wise, monthly, and day-of-week charts highlight fluctuations and peak demand windows across the timeline.
  * `B2B` shows very weak linear correlation with both quantity (**0.013757**) and amount (**0.015557**).

---

## Strategic Recommendations

* **Inventory & Merchandising:** Prioritize stock and promotional focus on high-performing apparel items (`T-SHIRT`, `SHIRT`, `BLAZZER`, `TROUSERS`) and high-demand sizes (`L`, `M`, `S`, `XL`, `XXL`, `3XL`).
* **Campaign Timing & Logistics:** Align promotions with peak dates, months, and days of the week, and review fulfillment/shipping splits to scale high-performing channels.
* **Data Quality & Growth Areas:** Reduce missing values (especially in fields like `currency` and `Amount`) at the data collection source, assess growth potential in niche categories, and revisit B2B order strategies if higher B2B contribution is a target.

---

## Tech Stack & Dependencies

* **Python 3**
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook / Google Colab

---

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/harshiita-analyst/Amazon-Sales-EDA.git](https://github.com/harshiita-analyst/Amazon-Sales-EDA.git)
   cd Amazon-Sales-EDA
