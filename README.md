# EmporiUm Sales Territory Analysis
### Business Analysis with Python

**Analyst:** Herbert Agbozo  
**Program:** Year Up United — Data Analyst Training Academy  
**Project:** Capstone 2 — Business Analysis with Python  
**Assigned Territories:** Colorado and Maryland  
**Analysis Period:** January 2022 – December 2025

---

## Project Overview

This project analyzes EmporiUm's sales performance across its Colorado and Maryland territories using Python. The objective was to examine store revenue, rewards customer spending, product performance, and transaction activity to identify meaningful business trends and marketing opportunities.

The analysis covers 27 stores across both territories and uses four years of sales data.

Through data preparation, merging, aggregation, and visualization, this project translates raw business data into findings that can support more informed business decisions.

## Business Questions

The analysis addresses six core business questions:

1. Who manages the assigned territories, and which stores belong to each territory?
2. What is the monthly in-store revenue for each territory?
3. Which stores generate the most revenue?
4. Who are the highest-spending rewards customers in each territory?
5. Which product categories and individual products generate the most revenue and transactions?
6. What marketing strategies should EmporiUm prioritize for the next quarter?

## Tools and Technologies

- **Python:** Primary programming language.
- **Pandas:** Data cleaning, merging, grouping, and analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Jupyter Notebook:** Analysis environment.

## Datasets

Five datasets were used:

- `StoreSales.csv` — Transaction-level sales information.
- `StoreDetail.csv` — Store locations and territory management information.
- `Products.csv` — Product information.
- `ProductCategories.csv` — Product category and subcategory information.
- `customer_list.csv` — Rewards customer information.

## Key Findings

### 1. Territory and Store Performance

The analysis identified 27 stores across the assigned territories:

- Colorado: 18 stores, managed by Jim Heck.
- Maryland: 9 stores, managed by Shruti Reddy.

North Harford, Maryland, generated the highest revenue at **$8,708,119.00**, substantially exceeding the other stores.

Denver, Colorado, ranked second with **$917,471.53**, followed by Greeley at **$640,368.11** and Germantown at **$584,675.92**.

North Harford recorded 69,530 transactions, with an average transaction value of approximately $125.24. Its unusually high transaction volume warrants further validation. The analysis identifies this as an anomaly requiring investigation without assuming a cause.

### 2. Rewards Customer Performance

The highest-spending rewards customers identified in each territory were:

- **Colorado:** Gloria Mendoza — $7,855.66 across 15 transactions.
- **Maryland:** Cole Brown — $7,602.28 across 26 transactions.

Gloria spent $253.38 more despite making 11 fewer transactions.

These findings demonstrate different customer spending patterns and provide opportunities for more targeted rewards-member engagement and retention strategies.

### 3. Product Category Performance

Technology & Accessories was the leading revenue category in both territories:

- Colorado: **$4,554,123.47**
- Maryland: **$7,826,937.84**

Textbooks ranked second in both territories.

Maryland generated more revenue and transactions across every product category compared with Colorado.

### 4. Individual Product Performance

All 20 products appearing in the two territory top-ten rankings were laptops.

Notable products included:

- **MSI Creator Z16:** Maryland's highest-revenue product at $306,883.80; ranked second in Colorado.
- **Apple MacBook Pro (M2, 14-inch):** Colorado's highest-revenue product at $185,511.60; ranked third in Maryland.

These findings highlight opportunities for targeted laptop promotions and complementary accessory bundles.

### 5. Average Transaction Value

Average transaction value was calculated by dividing total category revenue by the number of transactions.

Key results:

- Technology & Accessories: approximately $465 in both territories.
- Textbooks: approximately $173 in both territories.
- Stationery and Supplies: approximately $10 in both territories.

Stationery generated substantial transaction volume despite having the lowest average transaction value, presenting an opportunity to test bundles, multi-item discounts, and complementary product recommendations.

## Marketing Recommendations

Based on the findings, the analysis identified four strategic priorities:

1. **Invest in Proven Demand:** Maintain marketing focus on Technology & Accessories and expand textbook promotions.
2. **Increase Purchase Value:** Test stationery bundles, multi-item offers, and complementary product recommendations.
3. **Replicate Successful Performance:** Investigate Maryland's higher transaction volume and identify strategies that could potentially be applied in Colorado.
4. **Investigate Unusual Performance:** Validate North Harford's exceptional transaction volume before drawing conclusions.

These recommendations represent opportunities supported by the analysis and should be evaluated through future business activity.

## Data Quality Considerations

During product and category preparation, inconsistencies were identified in the original source data.

- A duplicate CategoryID and SubcategoryID combination contained conflicting subcategory labels.
- Five products had subcategory IDs that did not match their assigned category IDs.
- The final territory product-sales dataset retained all **135,964 transactions**.
- A total of **1,274 transactions** had missing subcategory labels after the corrected merge process.

The data preparation approach preserved category information and transaction records while documenting the remaining subcategory limitations.

## Visualizations

The project includes eight Matplotlib visualizations:

1. Top 10 stores by total revenue.
2. Top stores by revenue excluding North Harford.
3. Top 10 rewards customers in Colorado.
4. Top 10 rewards customers in Maryland.
5. Total revenue by product category and territory.
6. Transaction count by product category and territory.
7. Top 10 products by revenue in Colorado.
8. Top 10 products by revenue in Maryland.

These visualizations support comparisons across stores, customers, product categories, and individual products.

## Project Presentation

**10-Minute Python Notebook Walkthrough:** [Watch Video](https://drive.google.com/file/d/1A7MCRhox0xNNUE4HZsPhg2X1G77RThBY/view?usp=sharing)

**Business Presentation:** `EmporiUm_Sales_Territory_Analysis.pptx`

## Repository Contents

- `agbozo_sales_analysis.ipynb` — Complete Python analysis.
- `StoreSales.csv` — Sales transaction data.
- `StoreDetail.csv` — Store and territory information.
- `Products.csv` — Product information.
- `ProductCategories.csv` — Product category information.
- `customer_list.csv` — Rewards customer information.
- `README.md` — Project overview, findings, and documentation.
- `EmporiUm_Sales_Territory_Analysis.pptx` — Business presentation.

## Conclusion

This project demonstrates how Python can be used to prepare, analyze, and visualize business data to identify meaningful patterns and opportunities.

The findings highlight the importance of Technology & Accessories and Textbooks, differences in territory performance, customer spending patterns, and areas requiring additional investigation.

The ultimate objective is to translate these findings into informed marketing decisions and stronger business performance across both territories.
