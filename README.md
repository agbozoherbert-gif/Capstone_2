# EmporiUm Sales Territory Analysis
### Colorado and Maryland

**Analyst:** Herbert Agbozo  
**Project:** Python Capstone 2 — Business Analysis  
**Program:** Year Up United — Data Analytics

## Project Overview

This project analyzes EmporiUm's sales performance across its Colorado and Maryland territories using Python. The analysis covers transaction data from January 2022 through December 2025.

The objective is to evaluate store performance, monthly revenue trends, rewards customer purchasing behavior, and product category performance to identify opportunities for future marketing investment.

## Business Questions

The analysis addresses six core business questions:

1. Who manages the assigned territories, and which stores belong to each territory?
2. What is the monthly revenue performance of each territory?
3. Which stores generate the highest sales revenue?
4. Who are the highest-spending rewards customers in each territory?
5. Which product categories and individual products generate the most revenue and transactions?
6. Where should EmporiUm focus its next-quarter marketing efforts?

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- GitHub
- Jupyter Notebook

## Analysis and Key Findings

### 1. Territory Overview

The analysis covered 27 stores across two territories:

- **Colorado:** 18 stores, managed by Jim Heck.
- **Maryland:** 9 stores, managed by Shruti Reddy.

### 2. Monthly Revenue Analysis

Sales transactions were analyzed from January 2022 through December 2025.

The analysis produced 96 monthly observations, representing 48 months for each territory.

### 3. Store Performance

North Harford, Maryland, ranked first in total revenue with **$8,708,119.00**.

Other leading locations included:

- Denver, Colorado: $917,471.53
- Greeley, Colorado: $640,368.11
- Germantown, Maryland: $584,675.92

North Harford's unusually high transaction volume was investigated across the four-year period. Its performance was consistently high, although additional business context is needed to explain the difference.

### 4. Rewards Customer Analysis

The analysis identified 14,206 matched rewards transactions across the assigned territories.

Top-spending customers:

- **Colorado:** Gloria Mendoza — $7,855.66 across 15 transactions.
- **Maryland:** Cole Brown — $7,602.28 across 26 transactions.

### 5. Product Category and Sales Analysis

Technology & Accessories was the leading revenue-generating category in both territories:

- **Colorado:** $4,554,123.47
- **Maryland:** $7,826,937.84

Textbooks ranked second in both territories.

The individual product analysis also identified laptops as prominent revenue generators. The MSI Creator Z16 and Apple MacBook Pro (M2, 14-inch) appeared among the top-performing products in both territories.

### 6. Marketing Recommendations

Based on the findings, the analysis recommends:

1. Maintain marketing investment in Technology & Accessories.
2. Expand textbook promotions around academic purchasing periods.
3. Increase stationery purchase values through bundles and complementary product promotions.
4. Promote high-performing laptops and related accessories.
5. Investigate Maryland's higher transaction volume and identify strategies that could be applied in Colorado.

## Data Quality Considerations

During product analysis, two source-data issues were identified:

- A duplicate combination of CategoryID and SubcategoryID had conflicting subcategory labels.
- Five products had inconsistent category and subcategory identifiers, resulting in 1,274 transactions without a matched subcategory.

The final product lookup was
