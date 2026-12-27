# E-Commerce Sales Intelligence | Python Data Analysis

## Project Overview

This project explores real-world e-commerce transaction data using Python to identify sales trends, top-performing products, and potential returns.

The analysis focuses on data cleaning, exploratory data analysis, and visual storytelling to support business decision-making.

## Dataset

- Dataset: Online Retail
- Source: [UCI Machine Learning Repository - Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- Records: 541,909
- Features: 8
- Currency: GBP (£)
- Period: December 2010 to December 2011

The dataset contains transaction-level information, including products, quantities, prices, invoice dates, customers, and countries.

## Tools and Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Analysis Performed

- Examined missing values and data quality
- Explored monthly sales revenue trends
- Identified the top 10 products by sales revenue
- Compared complete months to avoid misleading partial-month comparisons
- Investigated negative transaction values and potential returns

## Key Findings

1. **Top-performing product:** REGENCY CAKESTAND 3 TIER generated approximately £175,000 in sales revenue in the analysis.
2. **Peak sales month:** November 2011 recorded approximately £1.46 million in sales revenue.
3. **Seasonal pattern:** Sales revenue increased substantially during the autumn months, suggesting a potential seasonal effect.
4. **Data quality:** Missing customer identifiers and product descriptions require careful handling.
5. **Returns:** Negative transaction values require separate investigation before interpreting net sales performance.

## Visualizations

The Jupyter Notebook includes three visualizations:

- Top 10 Products by Sales Revenue
- Monthly E-Commerce Sales Revenue
- Monthly Sales Revenue – Complete Months

## Business Implications

- Monitor high-revenue products for inventory planning.
- Investigate seasonal sales patterns before forecasting demand.
- Analyze returns separately to better understand revenue adjustments.
- Improve data quality before building advanced business intelligence dashboards.

## Project Status

Exploratory analysis completed. Further validation, documentation, and advanced business metrics are planned.

## Notebook

See ecommerce_sales_analysis.ipynb for the Python code, analytical outputs, and visualizations.
