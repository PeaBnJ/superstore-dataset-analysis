# Retail Sales & Profitability Analysis

This project is an end-to-end Business Intelligence fun project using **Microsoft Power BI** to analyze retail sales performance, profitability, regional contributions, and discount-related profitability patterns. 

---

## Dashboard Preview

Interactive Power BI dashboard containing sales performance, profitability metrics, monthly trends, product categories, and regional analysis.

![Power BI Dashboard](https://raw.githubusercontent.com/PeaBnJ/superstore-dataset-analysis/main/retail-sales-analysis/screenshots/dashboard.png)

---

## Business Objectives
The project aims to answer the following business questions:

1. How is the overall sales and profitability performance?
2. Which product categories and sub-categories generate the highest and lowest profits?
3. Which regions contribute most to overall profitability?
4. How do discount levels relate to sales and profitability?
5. Which product categories require further profitability investigation?

---

## Tools & Dataset

### Tools

| Tool                       | Purpose                                                |
| -------------------------- | ------------------------------------------------------ |
| Microsoft Power BI Desktop | Data modeling and dashboard development                |
| Power Query                | Data import, transformation, profiling, and validation |
| DAX                        | Measures and calculated columns                        |
| Git & GitHub               | Version control and project documentation              |
### Dataset
**Dataset:** Sample Superstore
**Source:** [Kaggle – Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
**Format:** CSV
**Analysis Period:** 2014–2017

---

## Project Workflow

1. **Data Collection**
2. **Data Preparation**
3. **Data Quality Assessment**
4. **Data Modeling**
5. **Data Analysis** 
6. **Data Visualization**
7. **Business Insights**

---

## Key Findings

### 1. Overall Performance

|KPI|Result|
|---|---|
|Total Sales|$2,297,200.86|
|Total Profit|$286,397.02|
|Total Orders|5,009|
|Profit Margin|12.47%|

### 2. Category Profitability

Furniture records the lowest profit margin among the three product categories:

|Category|Total Profit|Profit Margin|
|---|---|---|
|Technology|$145,454.95|17.40%|
|Office Supplies|$122,490.80|15.48%|
|Furniture|$18,451.27|2.49%|

### 3. Regional Profit Contribution

West and East together contribute approximately **69.81%** of total profit.

| Region  | Total Profit | Profit Contribution |
| ------- | ------------ | ------------------- |
| West    | $108,418.45  | 37.86%              |
| East    | $91,522.78   | 31.96%              |
| South   | $46,749.43   | 16.32%              |
| Central | $39,706.36   | 13.86%              |

### 4. Sub-Category Profitability

Tables records the largest loss among the analyzed sub-categories, with a negative profit of **$17,725.48** and a profit margin of **-8.56%**.

Bookcases and Supplies also report negative profitability.

### 5. Discount-Level Profitability

Profitability varies across discount groups. Transactions in the Very High Discount group have a profit margin of **-48.16%**, while transactions without discounts have a margin of **29.51%**.

Deeper category-level analysis shows that:

- Office Supplies records the largest loss within the Very High Discount group.
- Furniture has the largest cumulative negative contribution across the loss-making discount groups.

These findings indicate a connection between discount levels and profitability but does not establish a causal relationship.

---
## Repository Structure

```text
retail-sales-analysis/
│
├── data/
│   └── Sample_Superstore.csv
│
├── dashboard/
│   └── Retail_Sales_Analysis.pbix
│
├── reports/
│   ├── REPORT.md
│   └── Retail_Sales_Analysis.pdf
│
├── screenshots/
│   ├── dashboard-overview.png
│   └── profitability-analysis.png
│
├── documentation/
│   └── DATA_QUALITY.md
│
└── README.md
```

---

## Documentation & Deliverables

| Resource                                                        | Description                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------------- |
| [Business Intelligence Report](reports/reports.md)              | Detailed methodology, analysis, findings, and recommendations |
| [Data Quality Documentation](documentation/data_quality.md)     | Data preparation, profiling, validation, and modeling details |
| [Power BI Dashboard](dashboard/Retail_Sales_Analysis.pbix)      | Interactive dashboard and analytical visualizations           |
| [Dashboard Preview](screenshots/dashboard.png)                  | Main dashboard screenshot                                     |
| [Profitability Analysis](screenshots/profitabilityanalysis.png) | Additional analytical visualizations                          |
