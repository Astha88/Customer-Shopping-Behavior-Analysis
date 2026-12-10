# Customer Shopping Behavior – Raw Dataset

## Overview

This folder contains the raw dataset used for the **Customer Shopping Behavior Analysis** project. The dataset provides information about customer demographics, purchasing patterns, product preferences, payment methods, and shopping behavior.

The raw data will be cleaned, preprocessed, and analyzed to identify meaningful insights and understand customer purchasing trends.

## Dataset Information

| Attribute | Details |
|---|---|
| Dataset Name | Customer Shopping Behavior |
| File Name | `customer_shopping_behavior.csv` |
| Total Records | 3,900 |
| Total Columns | 18 |
| File Format | CSV |
| Dataset Type | Raw Dataset |

## Dataset Features

The dataset contains the following 18 columns:

| Column Name | Description |
|---|---|
| Customer ID | Unique identifier assigned to each customer. |
| Age | Age of the customer. |
| Gender | Gender of the customer. |
| Item Purchased | Product purchased by the customer. |
| Category | Category of the purchased product. |
| Purchase Amount (USD) | Amount spent by the customer in USD. |
| Location | Customer's location. |
| Size | Size of the purchased product. |
| Color | Color of the purchased product. |
| Season | Season during which the purchase was made. |
| Review Rating | Rating provided by the customer. |
| Subscription Status | Indicates whether the customer has a subscription. |
| Shipping Type | Shipping method selected by the customer. |
| Discount Applied | Indicates whether a discount was applied. |
| Promo Code Used | Indicates whether a promotional code was used. |
| Previous Purchases | Number of previous purchases made by the customer. |
| Payment Method | Payment method used for the transaction. |
| Frequency of Purchases | How frequently the customer makes purchases. |

## Data Quality

The initial inspection of the raw dataset identified:

- **37 missing values** in the `Review Rating` column.
- No missing values were identified in the remaining columns.
- Further checks will be performed to identify duplicate records, inconsistent values, and data quality issues.

## Data Preparation Plan

The raw dataset will go through the following preparation steps:

1. Inspect the dataset structure and data types.
2. Identify and handle missing values.
3. Check for duplicate records.
4. Validate data consistency.
5. Clean and preprocess the data.
6. Prepare the cleaned dataset for exploratory data analysis (EDA).

## Project Workflow

The dataset will be used across different stages of the project:

- **Python:** Data cleaning, preprocessing, and exploratory data analysis.
- **SQL:** Data querying and customer behavior analysis.
- **Power BI:** Data visualization and interactive dashboard development.

## Folder Structure

```text
Customer_Dataset/
│
├── customer_shopping_behavior.csv
└── README.md
```

## Important Note

This folder contains the original raw dataset. Data cleaning and preprocessing will be performed separately to preserve the original data.

The cleaned dataset and analysis results will be used in the subsequent stages of the project.

---

**Project:** Customer Shopping Behavior Analysis  
**Dataset Format:** CSV  
**Status:** Raw Dataset – Cleaning and Analysis Pending
