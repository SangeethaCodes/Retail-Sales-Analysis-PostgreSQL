# Retail-Sales-Analysis-PostgreSQL

## Project Overview

This project uses PostgreSQL to analyze retail transaction data and answer practical business questions related to sales performance, product categories, customer purchasing patterns, monthly revenue, and transaction timing.

The analysis involves inspecting the dataset, identifying and handling missing values, standardizing customer information, and using SQL queries to generate meaningful business insights.

## Project Objectives

- Inspect the structure and completeness of the retail sales dataset.
- Identify and handle missing values.
- Standardize gender values for consistency.
- Analyze sales performance across different product categories.
- Understand customer purchasing patterns and demographics.
- Identify high-value transactions and top-spending customers.
- Analyze monthly sales trends.
- Examine transaction activity across different times of the day.

## Tools & Technologies

- **Database:** PostgreSQL
- **Language:** SQL
- **Analysis:** SQL queries and aggregations

## Dataset Description

The project uses a transaction-level retail sales dataset stored in a table named `retail_sales`.

Each row represents a recorded sales transaction, identified by a unique `transaction_id`.

### Dataset Columns

| Column | Description |
|---|---|
| transaction_id | Unique identifier for each transaction (Primary Key) |
| sale_date | Date of the transaction |
| sale_time | Time of the transaction |
| customer_id | Customer identifier |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| price_per_unit | Price charged per unit |
| quantity | Number of units purchased |
| cogs | Cost of goods sold |
| total_sale | Total sales amount |

The dataset includes product categories such as Clothing, Beauty, and Electronics.

**Note:** The SQL report defines the table structure but does not specify the original dataset source. The dataset must be imported or inserted into PostgreSQL before running the analysis queries.

## Data Cleaning & Preparation

The following data preparation steps were documented in the project:

1. **Table Creation:** Created the `retail_sales` table with appropriate data types and a primary key on `transaction_id`.
2. **Initial Inspection:** Retrieved records using `SELECT` to inspect the table.
3. **Missing Value Identification:** Checked for NULL values across transaction, customer, product, and sales-related columns.
4. **Missing Value Removal:** Deleted records containing NULL values in the selected fields.
5. **Gender Standardization:** Converted gender values from `M` to `Male` and `F` to `Female`.
6. **Data Verification:** Retrieved the records again to verify the cleaned data.

The report also describes checking blank text fields and trimming surrounding spaces as part of data-quality preparation.

## SQL Concepts & Techniques Used

The project demonstrates the following PostgreSQL concepts:

- **DDL (Data Definition Language):** `CREATE TABLE`, `DROP TABLE IF EXISTS`
- **DML (Data Manipulation Language):** `UPDATE`, `DELETE`
- **Data Retrieval:** `SELECT`, `DISTINCT`
- **Filtering:** `WHERE`, `AND`, `IS NULL`
- **Sorting:** `ORDER BY`
- **Aggregation:** `SUM()`, `COUNT()`, `AVG()`, `ROUND()`
- **Grouping:** `GROUP BY`
- **Conditional Logic:** `CASE WHEN`
- **Common Table Expressions:** `WITH` (CTE)
- **Window Functions:** `RANK() OVER()`
- **Date Functions:** `EXTRACT()`
- **Limiting Results:** `LIMIT`
- **Primary Key Constraints:** Ensuring unique transaction identifiers


## Business Value

The analysis provides insights that can support several business decisions:

- **Sales Performance:** Comparing category-level sales helps management understand which product categories contribute most to revenue.
- **Marketing Strategies:** Customer demographics and purchasing patterns can help businesses develop more relevant marketing campaigns.
- **Customer Retention:** Identifying high-spending customers can support loyalty programs and targeted offers.
- **Seasonal Planning:** December's higher sales in both years suggest opportunities to investigate year-end promotions and prepare inventory.
- **Operational Planning:** Higher evening transaction activity can help management assess staffing and checkout requirements during busy periods.
- **Customer Reach:** Comparing unique customers across categories helps identify opportunities to attract more customers to lower-reach categories.
- **Data-Driven Decisions:** SQL provides a structured approach to organizing, filtering, aggregating, and analyzing retail sales data.

## Conclusion

This Retail Sales Analysis project demonstrates how PostgreSQL can be used to clean, organize, and analyze retail transaction data to answer practical business questions.

The analysis identified Electronics as the highest-performing sales category, highlighted December as the best-selling month in both years examined, identified high-spending customers, and revealed that evening had the highest transaction activity.

These insights can support better marketing, inventory management, customer-retention strategies, and operational planning.

Further analysis would be required to understand the reasons behind these patterns and determine their impact on profitability.

## Author
Sangeetha Gopal


