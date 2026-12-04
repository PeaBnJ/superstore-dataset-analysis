# Retail Sales & Profitability Analysis
**Business Intelligence Report**

| Project Information | Details                                                                        |
| ------------------- | ------------------------------------------------------------------------------ |
| Project             | Retail Sales & Profitability Analysis                                          |
| Author              | Satria Wisnu Wibowo                                                            |
| Dataset             | Sample Superstore                                                              |
| Analysis Period     | 2014–2017                                                                      |
| Tools               | Power BI, Power Query, DAX                                                     |
| Report Date         | 4 December 2026                                                                |
| Repository          | [GitHub Repository URL](https://github.com/PeaBnJ/superstore-dataset-analysis) |

---

## 1. Executive Summary

### 1.1 Project Overview

This project analyzes retail transaction data to evaluate sales performance, profitability, product category performance, regional contributions, and discount-related profitability patterns.

The analysis uses the Sample Superstore dataset and is implemented using Microsoft Power BI. The objective is to transform raw transaction data into meaningful business insights through data preparation, data modeling, analytical calculations, and interactive visualization.

### 1.2 Key Performance Indicators

|KPI|Result|
|---|---|
|Total Sales|$2,297,200.86|
|Total Profit|$286,397.02|
|Total Orders|5,009|
|Profit Margin|12.47%|

### 1.3 Key Findings

1. Furniture has the lowest profit margin among the three product categories, at 2.49%.
2. West and East contribute approximately 69.81% of total profit.
3. Tables records the largest loss among the analyzed sub-categories, at -$17,725.48.
4. Transactions in the Very High Discount group have the lowest profit margin, at -48.16%.
5. Office Supplies records the largest loss within the Very High Discount group, while Furniture has the largest cumulative negative contribution across the loss-making discount groups.

---

## 2. Project Background

### 2.1 Business Context

Retail businesses need to monitor sales performance and profitability to understand which products, categories, regions, and transaction conditions contribute to business performance.

High sales volume does not necessarily translate into high profitability. Therefore, analyzing revenue alongside profit, profit margin, and discount levels can help identify areas that require further investigation.

### 2.2 Problem Statement

This analysis addresses the following questions:
- How is overall retail sales and profitability performance?
- Which product categories and sub-categories contribute most to sales and profit?
- Which regions generate the highest profit?
- How do discount levels relate to transaction profitability?
- Which product categories require further profitability investigation?

### 2.3 Project Objectives

- Prepare and validate retail transaction data.
- Develop an analytical data model in Power BI.
- Calculate key business performance indicators using DAX.
- Analyze sales and profitability across different business dimensions.
- Develop an interactive dashboard to communicate findings.
- Identify potential areas for business improvement.

---

## 3. Dataset Description

### 3.1 Data Source

**Dataset:** Sample Superstore

**Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

**File:** `Sample - Superstore.csv`

**Description:**

The dataset contains retail transaction records, including order information, customer segments, product categories, sales, profit, quantity, and discount information.

### 3.2 Dataset Characteristics

| Attribute         | Description             |
| ----------------- | ----------------------- |
| Dataset Type      | Retail transaction data |
| Data Format       | CSV                     |
| Analysis Period   | 2014–2017               |
| Number of Records | 9994                    |
| Number of Columns | 21                      |

### 3.3 Key Analytical Fields

|Field|Description|
|---|---|
|Row ID|Transaction row identifier|
|Order ID|Order identifier|
|Order Date|Date the order was placed|
|Ship Date|Date the order was shipped|
|Segment|Customer segment|
|Region|Sales region|
|Category|Product category|
|Sub-Category|Product sub-category|
|Product Name|Product description|
|Sales|Transaction sales value|
|Quantity|Quantity sold|
|Discount|Discount applied|
|Profit|Transaction profit|

---

## 4. Methodology

### 4.1 Data Preparation

Data preparation was performed using Power Query in Power BI.

Activities included:

- Importing the CSV dataset.
- Inspecting column structures and data types.
- Assigning appropriate data types.
- Enabling data profiling features.
- Performing data quality validation.
- Loading the prepared dataset into Power BI.

### 4.2 Data Modeling

The analytical model consists of:

- `Orders`: the primary retail transaction table.
- `Calendar`: a date dimension table.

The Calendar table includes Date, Year, Month Number, Month, MonthYear, and MonthStart attributes.

A one-to-many relationship was done between `Calendar[Date]` and `Orders[Order Date]`.

### 4.3 DAX Measures

The following measures were developed:

|Measure|Calculation|
|---|---|
|Total Sales|SUM of Sales|
|Total Profit|SUM of Profit|
|Total Orders|DISTINCTCOUNT of Order ID|
|Profit Margin|Total Profit / Total Sales|
|Average Order Value|Total Sales / Total Orders|

### 4.4 Discount Classification

Transactions were classified into five discount groups:

|Discount Level|Discount Range|
|---|---|
|No Discount|0%|
|Low Discount|>0%–10%|
|Medium Discount|>10%–20%|
|High Discount|>20%–30%|
|Very High Discount|>30%|

---

## 5. Dashboard Overview

### 5.1 Dashboard Design

The interactive Power BI dashboard provides an overview of retail sales and profitability.

**Dashboard screenshot:**
![Power BI Dashboard](https://raw.githubusercontent.com/PeaBnJ/superstore-dataset-analysis/main/retail-sales-analysis/screenshots/dashboard.png)

### 5.2 Dashboard Components

|Component|Purpose|
|---|---|
|Total Sales|Monitor overall revenue|
|Total Profit|Monitor overall profitability|
|Total Orders|Monitor order volume|
|Profit Margin|Evaluate profitability|
|Monthly Sales Trend|Analyze sales over time|
|Sales by Category|Compare category sales|
|Profit by Region|Compare regional profit|
|Year Slicer|Filter by year|
|Region Slicer|Filter by region|
|Segment Slicer|Filter by customer segment|

### 5.3 Additional Analytical Visualizations

Additional visualizations were developed to investigate profitability in greater detail:

- Sub-category profitability table.
- Average Discount vs. Total Profit scatter chart.
- Profitability by Discount Level table.
- Profit by Discount Level and Category clustered column chart.

**Profitability analysis screenshot:**
![Profitability analysis](https://raw.githubusercontent.com/PeaBnJ/superstore-dataset-analysis/main/retail-sales-analysis/screenshots/profitabilityanalysis.png)


---
## 6. Business Analysis and Findings

### 6.1 Overall Performance

|KPI|Value|
|---|---|
|Total Sales|$2,297,200.86|
|Total Profit|$286,397.02|
|Total Orders|5,009|
|Profit Margin|12.47%|

### 6.2 Category Performance

| Category        | Sales       | Profit      | Profit Margin |
| --------------- | ----------- | ----------- | ------------- |
| Technology      | $836,154.03 | $145,454.95 | 17.40%        |
| Office Supplies | $719,047.03 | $122,490.80 | 17.04%        |
| Furniture       | $741,999.80 | $18,451.27  | 2.49%         |

**Finding:**

Furniture generates the highest sales but has a lower profit margin than Technology and Office Supplies.

**Business implication:**

Furniture requires further investigation into product-level profitability, pricing, discount practices, and other cost-related factors.

### 6.3 Regional Performance

| Region  | Total Profit | Profit Contribution |
| ------- | ------------ | ------------------- |
| West    | $108,418.45  | 37.86%              |
| East    | $91,522.78   | 31.96%              |
| South   | $46,749.43   | 16.32%              |
| Central | $39,706.36   | 13.86%              |

**Finding:**

West and East jointly contribute approximately 69.81% of total profit.

**Business implication:**

Further investigation can explore the sales composition and business practices associated with the West and East regions.

### 6.4 Sub-Category Profitability

|Sub-Category|Average Discount|Total Profit|Profit Margin|
|---|---|---|---|
|Tables|26.13%|-$17,725.48|-8.56%|
|Bookcases|21.11%|-$3,472.56|-3.02%|
|Supplies|7.68%|-$1,189.10|-2.55%|

**Finding:**

"Tables" records the largest loss among the analyzed sub-categories. "Bookcases" and "Supplies" also report negative profitability.

**Business implication:**

Prioritize "Tables" and "Bookcases" for product-level profitability investigation. "Supplies" should also be examined because its negative profitability occurs despite a relatively low average discount.

### 6.5 Discount-Level Profitability

|Discount Level|Total Sales|Total Profit|Profit Margin|
|---|---|---|---|
|No Discount|$1,087,908.47|$320,987.60|29.51%|
|Low Discount|$54,369.35|$9,029.18|16.61%|
|Medium Discount|$792,152.89|$91,756.30|11.58%|
|High Discount|$103,226.66|-$10,369.28|-10.05%|
|Very High Discount|$259,543.49|-$125,006.78|-48.16%|

**Finding:**

Profit margin declines across the discount groups, from 29.51% for transactions without discounts to -48.16% for Very High Discount transactions.

**Business implication:**

Review high-discount transactions, especially those above 20% and investigate their profitability at category and product levels.

### 6.6 Category-Level Discount Analysis

**Findings:**

- Office Supplies records the largest loss within the Very High Discount group.
- Furniture experiences negative profit contributions in both High Discount and Very High Discount groups.
- Furniture has the largest cumulative negative contribution across the loss-making discount groups.
- All three categories contribute positive profit in the No Discount group.

**Business implication:**

Discount policies should be evaluated by product category. Furniture requires broader profitability investigation, while Office Supplies warrants particular attention to very high-discount transactions.

### 6.7 Temporal Analysis

**Findings:**

- Peak sales month: November 2017.
- Lowest sales month: January 2014.
- Furniture shows relatively high sales activity in September, November, and December.

**Business implication:**

Further investigation into recurring seasonal patterns may support sales and inventory planning.

---

## 7. Recommendations

Based on the findings, the following actions are suggested:

1. Investigate the profitability of Furniture, especially Tables and Bookcases.
2. Review high-discount transactions and evaluate their profitability.
3. Investigate Office Supplies transactions receiving very high discounts.
4. Examine the business factors associated with regional profit differences.
5. Investigate monthly sales patterns to support future planning.

These recommendations are analytical suggestions based on observed historical patterns.

## 8. Limitations

- The analysis is based on historical transaction data from 2014–2017.
- The dataset is a public sample dataset and does not represent actual internal company operations.
- The available fields do not provide complete operational cost information.
- Observed relationships between discounts and profitability do not establish causation.
- Additional product-level and transaction-level analysis may be required before making business decisions.

## 9. Conclusion

This project demonstrates an end-to-end Business Intelligence workflow, from data preparation and validation to data modeling, DAX-based analysis, dashboard development, and business insight generation.

The analysis highlights differences in profitability across product categories, sub-categories, regions, and discount levels.

The findings provide potential areas for further investigation, particularly Furniture profitability and high-discount transactions.

## 10. References

1. Sample Superstore Dataset — [Kaggle Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
2. Microsoft Power BI Documentation — [https://learn.microsoft.com/power-bi/](https://learn.microsoft.com/power-bi/)
3. Microsoft DAX Documentation — [https://learn.microsoft.com/dax/](https://learn.microsoft.com/dax/)
4. **Project Repository:** [GitHub Repository URL]
