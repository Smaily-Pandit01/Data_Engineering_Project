# E-Commerce Sales Data Engineering Pipeline Using Databricks Lakeflow SDP
This project builds an end-to-end e-commerce sales data pipeline using the Medallion Architecture. Daily order-export CSV files are ingested into Databricks, preserved in Bronze, cleaned and validated in Silver, and prepared for business-level aggregations in Gold.

<img width="823" height="794" alt="Ecommerce_architecture" src="https://github.com/user-attachments/assets/70aa02c4-5b8d-4d69-879d-3229a690d147" />

# Table of Contents
-  [Business Problem and Objectives](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#business-problem-and-objectives)
-  [Architecture](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#architecture)
-  [Pipeline Lineage](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#pipeline-lineage)
-  [Tech Stack](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#tech-stack)
-  [Dataset](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#dataset)
-  [Layer Details](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#layer-details)
-  [Data Quality Rules](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#data-quality-rules)
-  [How to Run](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#how-to-run)
-  [Key Learnings](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#key-learnings)
-  [Future Improvements](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/E-Commerce_Sales_Data_Engineering_Pipeline_Project#future-improvements)

# Business Problem and Objectives
E-commerce businesses generate large volumes of sales data from multiple sources, including customer orders, products, payments, and transactions. However, this data is often raw, inconsistent, duplicated, and difficult to analyze directly.

Without a proper data engineering pipeline, businesses face challenges in maintaining data quality, tracking sales performance, identifying customer purchasing patterns, and generating accurate business reports.

The project aims to build an automated and scalable E-Commerce Sales Data Engineering Pipeline using Databricks Lakeflow Spark Declarative Pipelines (SDP) to transform raw sales data into reliable, analytics-ready datasets.

## Project Objectives
### 1. Automate Data Ingestion: 
Ingest raw e-commerce sales data into Databricks for further processing.
### 2. Implement Medallion Architecture: 
Organize data into Bronze, Silver, and Gold layers for structured data processing.
### 3. Data Cleaning and Transformation: 
Handle missing values, duplicates, inconsistent formats, and invalid records.
### 4. Ensure Data Quality: 
Apply validation rules and monitor data quality throughout the pipeline.
### 5. Build Automated Pipelines: 
Use Databricks Lakeflow SDP to automate data transformations and pipeline execution.
### 6. Generate Business Insights: 
Create aggregated datasets to analyze sales, revenue, products, customers, and regional performance.
### 7. Support Decision-Making: 
Provide reliable, analytics-ready data for business reporting and visualization through Databricks AI/BI dashboards.

# Architecture
ecommerce_orders.csv (Unity Catalog Volume) → Bronze (raw, traceable) → Silver (cleaned, validated) → Gold (business aggregates) → Databricks SQL / dashboards / BI tools

| Layer | Purpose | Key Actions |
|---|---|---|
| Bronze | Preserve source data | Raw source records with ingestion metadata. Table: bronze_orders_sdp. |
| Silver | Improve trust and consistency | Cleaned, standardized, typed, validated records. Tables silver_orders_cleaned and silver_orders_typed. |
| Gold | Serve business questions | Business aggregates and KPIs. Tables: gold_city_sales, gold_category_sales, gold_product_sales, gold_payment_analysis, gold_delivered_orders_summary, gold_sales_summary |

# Pipeline Lineage
<img width="1408" height="467" alt="Ecommerce_Pipeline_lineage" src="https://github.com/user-attachments/assets/09f8d934-da01-417c-bdea-832cc902fdf5" />

| Object | Type | Description |
|---|---|---|
| bronze_orders_sdp | Streaming Table | Raw ingested sales records |
| silver_orders_cleaned | Streaming Table | Cleaned and validated records |
| silver_orders_typed | Streaming Table | Convert blank strings to NULL, Datatypes  |
| gold_delivered_orders | Streaming table from silver_orders | Reusable input containing only Delivered records |
| gold_city_sales | Materialized view | City-wise delivered order count, revenue, average order value and revenue rank |
| gold_category_sales | Materialized view | Category-wise delivered order count, units sold, revenue, average order value and rank |
| gold_product_sales | Materialized view | Product-wise delivered order-record count, units sold, revenue, average selling price and rank |

# Tech Stack
- Databricks Free Edition
- Lakeflow Spark Declarative Pipelines (SDP)
- Apache Spark / PySpark
- Auto Loader (cloudFiles)
- Delta tables
- Unity Catalog volume

# Dataset
The learning dataset ecommerce_orders.csv is synthetic (made up for this project). It has 2001 rows and 11 columns .

# Layer Details
## Bronze Layer
- Reads the CSV from a Unity Catalog Volume: /Volumes/ecommerce_sdp/ecommerce_data/landing
- Keeps source values unchanged
- Adds ingestion metadata: e.g. _ingest_timestamp, _source_file

## Silver Layer
- Read the Bronze streaming table.
- Trim leading and trailing spaces and normalize repeated whitespace.
- Standardize descriptive text fields.
- Convert blank strings to NULL for fields subject to validation.
- Convert order_date to DATE, quantity to INT, and unit_price to DECIMAL(12,2).
- Derive order_amount as quantity multiplied by unit_price.
- Create intermediate tables to inspect each transformation stage.


## Gold Layer
- gold_delivered_orders : Reusable input containing only Delivered records.
- gold_city_sales : City-wise delivered order count, revenue, average order value and revenue rank.
- gold_category_sales : Category-wise delivered order count, units sold, revenue, average order value and rank.
- gold_product_sales : Product-wise delivered order-record count, units sold, revenue, average selling price and rank.

# Data Quality Rules

| Rule | Treatment |
|---|---|
| Completeness | Identify missing or NULL values in important columns |
| Uniqueness | Check duplicate bill_id and transaction records |
| Validity | Ensure quantity, unit_price and total_amount are valid |
| Accuracy | Verify total_amount and calculations |
| Consistency | Maintain consistent department_name, dates and payment status |
| Range Check | Identify negative quantities, prices and amounts |
| Referential Integrity | Ensure bill_id, patient_id and visit_id references are valid |
| Suspicious Records | Identify unusual total_amount or transactions for further investigation |

# How to Run
1. Upload hospital_billing_raw.csv to a Unity Catalog Volume and confirm read permissions.
2. Clone this repo into your Databricks workspace (Repos / Git folder).
3. Create a new Lakeflow Spark Declarative Pipeline and add the Python files under pipeline/ as source code.
4. Set the target catalog and schema.
5. Run the pipeline (Start or Full refresh).
6. Run the checks in validation/ and query the Gold tables.

# Key Learnings
- Understanding Medallion Architecture.
- Pyspark-based ETL pipeline development.
- Data cleaning and validation.
- Implementing data quality rules.
- Creating Gold summary tables.
- Data reconciliation and dashboard reporting.

# Future Improvements
- Automate ETL pipeline execution.
- Implement real-time data processing.
- Enhance data quality checks.
- Improve dashboard performance.
- Add advanced analytics and reporting.

# Author
## SMAILY P FULZELE

