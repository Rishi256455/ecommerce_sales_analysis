# E-commerce Sales Analysis using PySpark

## Project Overview
This project focuses on analyzing e-commerce sales data using **PySpark and Azure Databricks**. It demonstrates data loading, data cleaning, validation, transformation, storage, and business analysis.

## Technologies Used
- Python
- Apache Spark (PySpark)
- Azure Databricks
- Spark SQL
- Parquet
- Delta Lake
- GitHub

## Datasets
The project uses three CSV datasets:

- **Customers:** Customer ID, name, and city.
- **Orders:** Order ID, customer ID, product ID, quantity, amount, order date, and status.
- **Products:** Product ID, product name, category, and unit price.

## Project Workflow

1. Loaded CSV datasets into PySpark DataFrames.
2. Explored data using schema inspection, counts, and aggregations.
3. Handled missing values and removed duplicate records.
4. Validated business rules and referential integrity.
5. Joined customers, orders, and products datasets.
6. Performed business analysis using PySpark.
7. Saved transformed data in Parquet and Delta formats.
8. Queried the Delta table using Spark SQL.
9. Performed final data validation.

## Business Analysis
The project includes:
- Overall revenue analysis.
- Revenue by product and category.
- Revenue by city.
- Quantity sold per product.
- Average order amount.
- Order status analysis.
- Top-performing products.
- Customer-wise revenue.
- Completed order revenue.

## Key Results

- Total revenue: ₹340,000
- Electronics revenue: ₹220,000
- Furniture revenue: ₹105,000
- Accessories revenue: ₹15,000
- Top-performing product: Laptop

## Storage
The transformed sales dataset was saved in:
- Parquet format
- Delta Lake table

## Project Structure

```text
ecommerce-sales-analysis-pyspark/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   └── products.csv
│
├── notebook/
│   └── E-commerce Sales Analysis Project.py
│
└── README.md
```

## Learning Outcomes
- Working with PySpark DataFrames.
- Data cleaning and transformation.
- Joining multiple datasets.
- Performing aggregations and business analysis.
- Working with Parquet and Delta Lake.
- Writing Spark SQL queries.

