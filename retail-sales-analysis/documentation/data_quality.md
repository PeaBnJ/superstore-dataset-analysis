# Data Quality and Preparation
## 1. Overview

This document describes the data preparation, profiling, and validation activities performed for the **Retail Sales & Profitability Analysis** project. The purpose of this process is to assess the quality of the Sample Superstore dataset and prepare the transaction data for further analysis and visualization using Microsoft Power BI. Data preparation and profiling were performed using Power Query, while additional analytical structures were developed using DAX in Power BI.

### Scope

The documentation covers:

- Dataset information and structure.
- Data import and type transformation.
- Data profiling.
- Data quality validation.
- Data modeling preparation.
- Discount classification.
- Data quality limitations.

---

## 2. Data Source Information

| Attribute        | Details                                                                             |
| ---------------- | ----------------------------------------------------------------------------------- |
| Dataset Name     | Sample Superstore                                                                   |
| File Name        | `Sample_Superstore.csv`                                                             |
| File Format      | CSV                                                                                 |
| Data Source      | [Kaggle Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| Analysis Period  | 2014–2017                                                                           |
| Preparation Tool | Microsoft Power Query                                                               |
| Analysis Tool    | Microsoft Power BI Desktop                                                          |

### 2.1 Key Data Fields

|Field|Description|Analytical Purpose|
|---|---|---|
|Row ID|Transaction row identifier|Record identification and uniqueness validation|
|Order ID|Order identifier|Order counting|
|Order Date|Date when an order was placed|Time-based analysis|
|Ship Date|Date when an order was shipped|Date sequence validation|
|Segment|Customer segment|Customer segment analysis|
|Region|Sales region|Regional performance analysis|
|Category|Product category|Category-level analysis|
|Sub-Category|Product sub-category|Sub-category profitability analysis|
|Product Name|Product description|Product-level investigation|
|Sales|Transaction sales value|Revenue analysis|
|Quantity|Quantity sold|Transaction validation and analysis|
|Discount|Discount applied|Discount-level analysis|
|Profit|Transaction profit|Profitability analysis|

---

## 3. Data Preparation Process

### 3.1 Data Import

The dataset was imported into Microsoft Power BI Desktop using the **Text/CSV** connector.

The initial data inspection and transformation were performed in Power Query before loading the prepared data into the Power BI data model.

### 3.2 Data Type Transformation

Column data types were inspected and assigned according to their analytical purposes.

|Column|Data Type|
|---|---|
|Row ID|Whole Number|
|Order ID|Text|
|Order Date|Date|
|Ship Date|Date|
|Segment|Text|
|Region|Text|
|Category|Text|
|Sub-Category|Text|
|Product Name|Text|
|Sales|Decimal Number|
|Quantity|Whole Number|
|Discount|Decimal Number|
|Profit|Decimal Number|

### 3.3 Data Profiling

Power Query's built-in data profiling features were enabled to inspect the dataset.

|Feature|Purpose|
|---|---|
|Column Quality|Inspect valid, error, and empty values|
|Column Distribution|Examine value distribution and distinct values|
|Column Profile|Inspect detailed column statistics and value characteristics|

The profiling configuration was changed to evaluate the **entire dataset**, instead of relying only on the default preview sample.

## 4. Data Quality Validation

Several validation checks were performed to inspect important aspects of the transaction data.

|No.|Validation Check|Validation Condition / Objective|Result|
|---|---|---|---|
|1|Missing Values|Inspect missing values in important analytical columns|Pass|
|2|Duplicate Row ID|Check duplicate transaction row identifiers|Pass|
|3|Invalid Date Sequence|Identify records where `Ship Date < Order Date`|Pass|
|4|Negative Sales|Identify records where `Sales < 0`|Pass|
|5|Non-Positive Quantity|Identify records where `Quantity <= 0`|Pass|
|6|Discount Range|Check whether discount values fall outside the range of 0–1|Pass|

**Validation status:** All six recorded checks passed.

---

## 5. Data Modeling Preparation

After the data preparation and validation process, the dataset was successfully loaded into Power BI.

The analytical model uses the transaction table `Orders` and a dedicated date dimension table named `Calendar`.

### 5.1 Orders Table

The `Orders` table contains the prepared retail transaction records and serves as the primary source for sales and profitability calculations.

### 5.2 Calendar Table

A dedicated `Calendar` table was created using DAX to support time-based analysis.

|Column|Description|
|---|---|
|Date|Calendar date|
|Year|Calendar year|
|MonthNo|Numeric month|
|Month|Abbreviated month name|
|MonthYear|Month and year label|
|MonthStart|First day of the corresponding month|

The `Calendar` table was marked as a date table, using its `Date` column.

### 5.3 Relationship Configuration

The following relationship was established:

|Property|Configuration|
|---|---|
|Primary Table|Calendar|
|Primary Key|`Calendar[Date]`|
|Related Table|Orders|
|Foreign Key|`Orders[Order Date]`|
|Cardinality|One-to-Many (1:*)|
|Cross-filter Direction|Single|
|Relationship Status|Active|


---

## 6. Analytical Data Transformations

### 6.1 Discount Level Classification

A calculated column named `Discount Level` was created using DAX to group individual transaction discount values into five categories.

|Discount Level|Discount Range|
|---|---|
|No Discount|0%|
|Low Discount|Greater than 0% up to 10%|
|Medium Discount|Greater than 10% up to 20%|
|High Discount|Greater than 20% up to 30%|
|Very High Discount|Greater than 30%|

The classification enables comparisons of sales and profitability across different transaction discount levels.

### 6.2 Discount Level Sorting

An additional calculated column, `Discount Level`, was created to  categorize discounts based on their levels:

1. No Discount
2. Low Discount
3. Medium Discount
4. High Discount
5. Very High Discount

---
## 7. Final Data Preparation Summary

| Activity                                | Status    |
| --------------------------------------- | --------- |
| CSV Data Import                         | Completed |
| Data Type Inspection and Transformation | Completed |
| Data Profiling                          | Completed |
| Missing Value Validation                | Passed    |
| Duplicate Row ID Validation             | Passed    |
| Date Sequence Validation                | Passed    |
| Negative Sales Validation               | Passed    |
| Quantity Validation                     | Passed    |
| Discount Range Validation               | Passed    |
| Data Loading                            | Completed |
| Calendar Table Creation                 | Completed |
| Relationship Configuration              | Completed |
| Discount Level Classification           | Completed |
## 9. Tools Used

- **Microsoft Power BI Desktop** — Data modeling and analytical environment.
- **Power Query** — Data import, transformation, profiling, and validation.
- **DAX (Data Analysis Expressions)** — Calculated columns and analytical data preparation.

## 10. Related Project Documentation

- [Project README](README.md)
- [Business Intelligence Report](../reports/reports.md)
- [Power BI Dashboard](../dashboard/Retail_Sales_Analysis.pbix)