# Sales Performance Analysis & Dashboard (2020–2021)

Exploratory data analysis in Python and an interactive Power BI dashboard built on a public sales dataset from Kaggle (listed as "Bank Muamalat" sales).

![Power BI dashboard](VisualisasiMuamalatSalesPowerBI.png)

## Questions answered

1. How did monthly sales perform over 2020–2021?
2. Which product categories sold the most units?
3. Which categories generated the most revenue?
4. Which cities contributed the most sales?

## Key findings

- **Peak month:** June 2021 had the highest total sales (about 9.5M).
- **Most units vs most revenue:** eBooks sold the most units (3,123), but Robots generated the most revenue (about 74.4M) because of their higher prices.
- **Top city:** Washington led in both total sales (about 5.5M) and number of transactions (89).
- **Top products:** the "Sleepy Eye Blueprint" sold the most units (312), while the "MICR-23K Robot" brought in the most revenue (about 15.7M).

## Process

1. **Data check:** 3,339 transactions with 8 columns, from January 2020 to December 2021.
2. **Cleaning:** fixed data types (dates and prices), checked for duplicates and missing values (none found), and reviewed outliers.
3. **Feature engineering:** added a month-year column for monthly trends.
4. **Analysis:** aggregated sales by month, category, city, and product in Python.
5. **Dashboard:** built the visuals in Power BI.

## Files

| File | What it is |
|---|---|
| `MuamalatSales.ipynb` | Python notebook: cleaning and analysis |
| `VisualisasiMuamalatSales.pbix` | Power BI dashboard file |
| `VisualisasiMuamalatSalesPowerBI.png` | Dashboard screenshot |

## Tools

Python (pandas, NumPy, Matplotlib, Seaborn) and Power BI.
