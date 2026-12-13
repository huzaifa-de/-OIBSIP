# OIBSIP Projects

Data analysis and machine learning projects by **Huzaifa Khan**, completed for OIBSIP.

## Projects

| Task | Project | Focus | Folder |
|---|---|---|---|
| Level 1 · Task 1 | Retail Sales Exploratory Data Analysis | EDA and visualisation | [Open](HuzaifaKhan_Task1/Retail_Sales_EDA) |
| Level 1 · Task 2 | Retail Sales Exploratory Data Analysis | EDA and visualisation | [Open](Huzaifakhan_Task2/-OIBSIP/HuzaifaKhan_Task1/Retail_Sales_EDA) |
| Level 2 · Task 1 | House Price Prediction | Regression modelling | [Open](HuzaifaKhan_Level2_Task1/HuzaifaKhan_Level2_Task1/House_Price_Prediction) |

---

## 1. Retail Sales Exploratory Data Analysis

**Goal:** understand sales performance, customer demographics and product category performance.

**Data:** 1,000 retail transactions with date, customer age and gender, product category, quantity, price and total amount.

**Work done**
- Data quality checks (types, missing values, duplicates, invalid values)
- Descriptive statistics
- Monthly and quarterly sales trends
- Customer age and gender analysis
- Category analysis by quantity and revenue
- Correlation heatmap

**Key findings**
- Total revenue was 456,000 across 1,000 transactions (average 456).
- Electronics earned the most revenue (156,905), while Clothing sold the most units (894).
- May 2023 was the strongest month and September 2023 the weakest. January 2024 is only partly covered.
- Revenue was fairly balanced between female (232,840) and male (223,160) customers.

![Monthly sales trend](HuzaifaKhan_Task1/Retail_Sales_EDA/charts/monthly_sales_trend.png)

---

## 2. Retail Sales Exploratory Data Analysis (Level 1 · Task 2)

This submission currently contains the **same dataset, analysis description and charts as Task 1**. See the section above for the work done and key findings.

**Folder:** [Huzaifakhan_Task2/-OIBSIP/HuzaifaKhan_Task1/Retail_Sales_EDA](Huzaifakhan_Task2/-OIBSIP/HuzaifaKhan_Task1/Retail_Sales_EDA)

---

## 3. House Price Prediction with Linear Regression

**Goal:** predict house sale prices from area, location, rooms, age and quality.

**Data:** Ames Housing, 2,930 sales and 82 columns (2006–2010).

**Work done**
- EDA, outlier removal and missing value handling
- One-Hot Encoding and feature selection
- 80/20 train/test split
- Linear Regression, with Ridge and Lasso comparison
- Residual and coefficient analysis

**Results**

| Model | RMSE | R² |
|---|---|---|
| Linear Regression | $22,804 | 0.927 |
| Ridge | $22,804 | 0.927 |
| Lasso | $22,793 | 0.927 |
| Linear Regression on log price | $19,601 | 0.946 |

**Key findings**
- Living area, basement area, overall quality and neighbourhood are major price drivers.
- Older homes and townhouses or duplexes are linked to lower prices.
- Cross-validation R² is about 0.90, a fairer estimate than the single test split.
- Residuals of the basic model are curved and widen for expensive homes; modelling log price reduces this.

![Actual vs predicted prices](HuzaifaKhan_Level2_Task1/HuzaifaKhan_Level2_Task1/House_Price_Prediction/charts/05_actual_vs_predicted.png)

---

## Tech Stack
Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## How to Run
```bash
git clone https://github.com/huzaifa-de/-OIBSIP.git oibsip
cd oibsip
pip install pandas numpy scikit-learn matplotlib seaborn notebook
jupyter notebook
```
Then open the notebook inside the project folder you want and run all cells.

## Author
**Huzaifa Khan** · [GitHub](https://github.com/huzaifa-de)
