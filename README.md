# Retail-Sales-Analysis-PostgreSql
# Retail Sales Analysis using PostgreSQL

## Project Overview
This project demonstrates an end-to-end retail sales data analysis workflow using PostgreSQL. The script covers database table creation, data cleaning and standardization, and exploratory data analysis (EDA) to answer 10 core business questions regarding sales performance, customer demographics, and purchasing patterns.

## Objectives
- **Database Setup:** Design and structure the `retail_sales` table within the `Retail` database.
- **Data Cleaning & Standardization:** Identify and remove incomplete records containing `NULL` values and standardize categorical text fields for consistency.
- **Exploratory Data Analysis (EDA):** Write SQL queries to extract actionable insights across product categories, customer demographics, seasonal trends, and daily shift distributions.

## Tools Used
- **Database:** PostgreSQL
- **Language:** SQL (DDL, DML, DQL)
- **File:** CSV

## Dataset Description
The analysis is performed on a single table named `retail_sales` inside the `Retail` database. The schema consists of 11 columns:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `transaction_id` | `INT` (Primary Key) | Unique identifier for each sales transaction |
| `sale_date` | `DATE` | Date when the transaction occurred |
| `sale_time` | `TIME` | Time when the transaction occurred |
| `customer_id` | `INT` | Unique identifier for each customer |
| `gender` | `VARCHAR(15)` | Gender of the customer (`Male` or `Female`) |
| `age` | `INT` | Age of the customer |
| `category` | `VARCHAR(15)` | Product category (e.g., `Clothing`, `Beauty`) |
| `price_per_unit` | `FLOAT` | Retail price per single unit of the product |
| `quantity` | `INT` | Number of units sold in the transaction |
| `cogs` | `FLOAT` | Cost of Goods Sold |
| `total_sale` | `FLOAT` | Total revenue generated from the transaction |

## SQL Concepts Applied
- **Data Definition Language (DDL):** `DROP TABLE IF EXISTS`, `CREATE TABLE`, Primary Key constraints.
- **Data Manipulation Language (DML):** `DELETE` (removing incomplete rows), `UPDATE` (standardizing column values).
- **Data Query Language (DQL) & Filtering:** `SELECT`, `WHERE`, logical operators (`AND`, `OR`), comparison operators, `DISTINCT`, `ORDER BY`, `LIMIT`.
- **Aggregate Functions & Grouping:** `SUM()`, `COUNT()`, `COUNT(DISTINCT)`, `AVG()`, `ROUND()`, `GROUP BY`.
- **Date & Time Functions:** `EXTRACT(YEAR FROM ...)`, `EXTRACT(MONTH FROM ...)`, time-based conditional filtering.
- **Conditional Logic:** `CASE WHEN ... THEN ... ELSE ... END` for shift categorization.
- **Common Table Expressions (CTEs) & Window Functions:** `WITH` clause combined with `RANK() OVER (PARTITION BY ... ORDER BY ...)` to rank monthly sales per year.

## Data Cleaning Steps
1. **NULL Value Inspection:** Queried the `retail_sales` table across all 11 columns using `IS NULL` conditions to detect missing or incomplete records.
2. **Record Removal:** Executed a `DELETE` statement to remove any rows containing `NULL` values across any column to ensure complete data integrity.
3. **Categorical Standardization:** Inspected unique values in the `gender` column (`SELECT DISTINCT gender`) and standardized abbreviated values using `UPDATE` statements—converting `'M'` to `'Male'` and `'F'` to `'Female'`.
4. **Verification:** Ran `SELECT *` queries post-cleaning to verify that the dataset was clean and standardized before analysis.

## Business Questions & Analytical Approach
The project answers the following 10 business questions through structured SQL queries:

1. **Specific Date Sales:** Retrieve all columns for sales made on November 5, 2022 (`sale_date = '2022-11-05'`).
2. **Category & Volume Filtering:** Retrieve all transactions in the `Clothing` category where the quantity sold was greater than 2 during November 2022 (`2022-11-01` to `2022-11-30`).
3. **Category Revenue & Order Volume:** Calculate total net sales (`SUM(total_sale)`) and total orders (`COUNT(transaction_id)`) for each product category.
4. **Customer Demographics by Category:** Calculate the average age (`ROUND(AVG(age), 2)`) of customers purchasing from the `Beauty` category.
5. **High-Value Transactions:** Retrieve all transactions where `total_sale` was greater than or equal to 1000, ordered by sale amount.
6. **Gender & Category Breakdown:** Calculate the total number of transactions segmented by `gender` and `category`.
7. **Monthly Sales & Peak Performance:** Calculate total monthly sales for each year using `EXTRACT` and identify the highest-selling month per year using a CTE and the `RANK()` window function.
8. **Top Customers:** Identify the top 5 customers based on highest cumulative `total_sale`.
9. **Unique Customer Reach:** Calculate the count of unique customers (`COUNT(DISTINCT customer_id)`) who purchased from each category.
10. **Shift-Based Order Analysis:** Categorize transactions into three daily shifts using a `CASE` statement and count total orders per shift:
    - **Morning:** Before `12:00:00`
    - **Afternoon:** `12:00:00` to before `18:00:00`
    - **Evening:** `18:00:00` onward

## Key Analytical Capabilities (Findings Framework)
Because the source file contains the SQL script rather than query output tables, running the script generates direct metrics for:
- **Category Performance:** Exact net revenue, order counts, and unique customer reach per product category.
- **Demographic Profiling:** Transaction distribution across gender segments and average customer age within targeted categories (`Beauty`).
- **Seasonality & Peaks:** Identification of the #1 revenue-generating month for every year present in the dataset.
- **Customer Concentration:** Identification of the top 5 revenue-generating customer IDs and high-ticket transactions (`>= 1000`).
- **Operational Peak Hours:** Order volume comparison across Morning, Afternoon, and Evening shifts.

## Business Value
- **Inventory & Category Planning:** Helps retail teams identify top-performing categories and bulk-purchasing behavior (such as Clothing orders exceeding 2 units) to optimize stock levels.
- **Targeted Marketing:** Enables demographic-focused campaigns by linking gender and age profiles to specific product categories.
- **Staffing & Operations:** Assists store management in aligning staff schedules with peak shopping shifts (Morning, Afternoon, or Evening).
- **Customer Retention:** Identifies top-spending customers and high-value transactions to support loyalty programs.

## Conclusion
This project establishes a clean, reliable PostgreSQL database and a reusable analytical query suite for retail sales data. By combining foundational data cleaning with intermediate-to-advanced SQL techniques—such as CTEs, window functions, and conditional `CASE` logic—the analysis transforms raw transactional records into structured business intelligence ready for executive decision-making.
