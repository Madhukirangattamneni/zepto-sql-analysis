# Zepto E-commerce SQL Data Analysis Project

## Overview
This project is a SQL-based data analysis of an e-commerce inventory dataset from Zepto. It was completed as a personal portfolio project to practice working with real-world retail data using PostgreSQL and to demonstrate analytical thinking through SQL.

The analysis focuses on understanding product pricing, discounts, stock availability, and inventory distribution using structured queries.

---

## Dataset Description
The dataset represents product inventory data scraped from Zepto’s platform and sourced from Kaggle. Each record is assigned a unique SKU identifier in PostgreSQL. Duplicate product names may exist due to variations in package sizes, weights, pricing, discounts, or repeated listings.

**Dataset Source:**  
https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset

### Columns
- **sku_id**: Unique identifier assigned to each inventory record
- **name**: Product name
- **category**: Product category
- **mrp**: Maximum Retail Price (converted from paise to INR)
- **discountPercent**: Discount applied on MRP
- **discountedSellingPrice**: Final selling price after discount (INR)
- **availableQuantity**: Units available in inventory
- **weightInGms**: Product weight in grams
- **outOfStock**: Boolean flag indicating stock availability
- **quantity**: Units per package

---

## Tools Used
- PostgreSQL
- pgAdmin 4
- SQL

---

## Analysis Workflow

### 1. Database and Table Creation
A relational table was created in PostgreSQL with appropriate data types to store the inventory data.

### 2. Data Import
The dataset was imported using pgAdmin’s CSV import functionality. Encoding issues were resolved by converting the file to UTF-8 format prior to import.

### 3. Data Exploration
Initial exploration was performed to:
- Count the total number of records
- Review sample data
- Identify null values
- Analyze distinct product categories
- Compare in-stock and out-of-stock products
- Detect duplicate product names across multiple inventory records

### 4. Data Cleaning
Data cleaning queries were prepared to:
- Identify records with invalid pricing (MRP equal to zero)
- Remove records with zero MRP
- Convert pricing fields from paise to rupees for consistency
- Verify pricing values after currency conversion

### 5. Business Analysis
SQL queries were written to answer business-focused questions, including:
- Identifying top products based on discount percentage
- Finding high-MRP products that are out of stock
- Estimating inventory selling value by product category
- Filtering high-priced products with low discounts
- Ranking categories by average discount percentage
- Calculating price per gram to assess value for money
- Grouping products based on weight categories
- Computing total inventory weight by category

### 6. Key Performance Indicator (KPI) Analysis
Additional SQL queries were implemented to:
- Calculate total inventory records and product categories
- Identify the total number of out-of-stock records
- Calculate the out-of-stock percentage
- Estimate the available inventory selling value
- Verify product pricing values in INR

---

## Repository Structure

    zepto-sql-analysis/
    │
    ├── README.md
    ├── zepto_queries.sql
    └── screenshots/

---

## How to Run
1. Create a PostgreSQL database.
2. Open pgAdmin and connect to the database.
3. Create the inventory table using the provided SQL script.
4. Download the dataset from the Kaggle source.
5. Import the CSV dataset into the PostgreSQL table.
6. Execute the data exploration and cleaning queries.
7. Execute the business analysis and KPI queries to reproduce the results.

**Note:** Execute the currency conversion UPDATE only once after importing fresh data containing prices in paise. Repeated execution will incorrectly reduce the pricing values.

---

## Notes
This project was completed for personal learning and portfolio purposes and focuses on applying SQL to realistic business problems using retail inventory data.

The estimated inventory selling value represents the discounted selling price multiplied by the available quantity. It does not represent actual sales revenue.

Repeated product listings may affect inventory estimates and should be investigated before making business decisions.

---

## Author
Gattamneni Madhu Kiran

Developed as a personal data analysis portfolio project using PostgreSQL.

---

## SQL Analysis Results

### Data Exploration

#### Dataset Preview
![Dataset Preview](screenshots/01_dataset_preview.png.png)

#### Total Records
![Total Records](screenshots/02_total_records.png.png)

#### Product Categories
![Product Categories](screenshots/03_product_categories.png.png)

#### Stock Availability
![Stock Availability](screenshots/04_stock_availability.png)

### Business Analysis

#### Q1. Top 10 Products by Discount Percentage
![Top Discounts](screenshots/05_top_discounts.png)

#### Q2. High MRP Products Out of Stock
![Out of Stock](screenshots/06_high_mrp_out_of_stock.png)

#### Q3. Estimated Inventory Selling Value by Category
![Category Inventory Value](screenshots/07_category_revenue.png)

#### Q4. High MRP and Low Discount Products
![Price Analysis](screenshots/08_high_price_low_discount.png)

#### Q5. Top 5 Categories by Average Discount
![Average Discount](screenshots/09_average_discount.png)

#### Q6. Price per Gram Analysis
![Price per Gram](screenshots/10_price_per_gram.png)

#### Q7. Product Weight Classification
![Weight Classification](screenshots/11_weight_categories.png)

#### Q8. Total Inventory Weight per Category
![Inventory Weight](screenshots/12_inventory_weight.png)

### Key Performance Indicator (KPI) Analysis

#### Q9. Total SKU Records and Product Categories
![Total SKUs and Categories](screenshots/13_total_skus_categories.png)

#### Q10. Total Out-of-Stock Records
![Out-of-Stock Count](screenshots/14_out_of_stock_count.png)

#### Q11. Out-of-Stock Percentage
![Out-of-Stock Percentage](screenshots/15_out_of_stock_percentage.png)

#### Q12. Estimated Available Inventory Selling Value
![Inventory Value](screenshots/16_inventory_value.png)

#### Q13. Price Unit Verification
![Price Verification](screenshots/17_price_verification.png)

---

## Key Findings

| Key Performance Indicator | Result |
|---|---:|
| Total Inventory Records | 3,732 |
| Product Categories | 14 |
| Out-of-Stock Records | 453 |
| Out-of-Stock Percentage | 12.14% |
| Estimated Available Inventory Selling Value | INR 22,43,080.60 |

The analysis identified 453 out-of-stock records, representing 12.14% of the analyzed inventory records. The estimated available inventory selling value was approximately INR 22.43 lakh.

These findings provide insights into inventory availability, product pricing, discount patterns, and potential stock replenishment opportunities.

---
