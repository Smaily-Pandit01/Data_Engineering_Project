# Manufacturing Production & Quality Analytics

An end-to-end Data Engineering and Analytics project built using Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, Medallion Architecture, Databricks Workflows and an AI/BI Dashboard.

<img width="890" height="749" alt="Manufacturing_architecture" src="https://github.com/user-attachments/assets/0f34a443-9248-49b9-ba16-d9d5ce0bdf65" />


# Table of Contents
-  [Project Overview](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#project-overview)
-  [Business Problem and Objectives](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#business-problem-and-objectives)
-  [Architecture](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#architecture)
-  [Pipeline Lineage](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#pipeline-lineage)
-  [Tech Stack](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#tech-stack)
-  [Dataset](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#dataset)
-  [Data Quality Rules](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#data-quality-rules)
-  [Reconciliation](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#reconciliation)
-  [Key Learnings](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Manufacturing_Production_and_Quality_Analytics#key-learnings)


# Project Overview

A manufacturing company operates multiple factories and production lines. It collects information about machines, production activities, quality inspections, and machine downtime in four separate CSV files.

This project builds an automated data pipeline to ingest these files, clean and validate the records, generate manufacturing analytics, orchestrate processing, and deliver the results through a dashboard.

| Item | Detail |
|---|---|
| Domain | Manufacturing and Production |
| Source | 4 CSV files |
| Platform | Databricks |
| Processing | PySpark |
| Storage | Delta Lake |
| Architecture | Medallion – Bronze, Silver, Gold |
| Pipeline | Lakeflow Spark Declarative Pipelines |
| Orchestration | Databricks Workflows |
| Reporting | Databricks AI/BI Dashboard |
| Alternative | Power BI |

# Business Problem and Objectives

The manufacturing company stores its operational data in different files. Production teams manually combine these files to understand production output, machine performance, product quality, and downtime.
The source data can contain quality issues that make reporting unreliable.

## Project Objectives

- Ingested four CSV files into Databricks.
- Preserved original source data in Bronze.
- Clean and standardized data in Silver.
- Applied practical data-quality validation.
- Separated valid and rejected records.
- Created Gold analytics tables.
- Build a Lakeflow SDP pipeline.
- Orchestrated execution using Databricks Workflows.
- Build an AI/BI Dashboard.

# Architecture

The project follows the Medallion Architecture with three layers.

## 1. Bronze Layer: Raw Ingestion

Ingested four CSV files using **Databricks Auto Loader** (`cloudFiles`)

- machines.csv
- production.csv
- quality_inspections.csv
- machine_downtime.csv

Raw data is stored in Delta tables along with source file and ingestion timestamp information.

## 2. Silver Layer: Cleansing and Validation

Processed the raw manufacturing datasets to improve data quality and prepare reliable data for further analysis.

- Applied data cleaning techniques to maintain consistency across all four datasets.
- Removed duplicate entries and handled incomplete records.
- Standardized machine details, production information, and inspection statuses.
- Ensured correct data formats for numerical, date, and timestamp fields.
- Verified production output and quality inspection values.
- Checked machine downtime records for valid start and end times.
- Applied validation rules to identify incorrect or inconsistent data.
- Maintained separate outputs for accepted and rejected records.
- Prepared refined datasets for Gold Layer business aggregations.

## 2. Gold Layer: Manufacturing Analytics

The Gold layer contains aggregated tables for reporting and dashboard development.
All Gold tables use validated Silver data.

| Table | Purpose |
|---|---|
| `gold_daily_production` | Daily production analysis |
| `gold_machine_performance` | Machine performance analysis |
| `gold_quality_analysis` | Product quality analysis |
| `gold_downtime_analysis` | Machine downtime analysis |

**Data Flow :**

`Four CSV files → Bronze → Silver (Valid + Rejected) → Gold → Lakeflow SDP → Databricks Workflows → AI/BI Dashboard`

# Pipeline Lineage

<img width="778" height="560" alt="Manufacturing_Pipeline_lineage" src="https://github.com/user-attachments/assets/ce1400c0-4b90-492e-99b9-31456acc900c" />

| Layer | Table | Contents |
|---|---|---|
| Bronze | bronze_machines | Raw machine records |
| Bronze | bronze_production | Raw production records |
| Bronze | bronze_quality_inspections | Raw inspection records |
| Bronze | bronze_machine_downtime | Raw downtime records |
| Silver | silver_machines | Valid machine records |
| Silver | silver_machines_rejected | Rejected machine records |
| Silver | silver_production | Valid production records |
| Silver | silver_production_rejected | Rejected production records |
| Silver | silver_quality_inspections | Valid inspection records |
| Silver | silver_quality_inspections_rejected |Rejected inspection records |
| Silver | silver_machine_downtime | Valid downtime records |
| Silver | silver_machine_downtime_rejected | Rejected downtime records |
| Gold | gold_daily_production | Daily production analytics |
| Gold | gold_machine_performance | Machine performance |
| Gold | gold_quality_analysis | Quality analytics |
| Gold | gold_downtime_analysis | Downtime analytics |

# Tech Stack
- Databricks
- Lakeflow Spark Declarative Pipelines (SQL)
- Unity Catalog (Volumes)
- Delta Lake
- PySpark
- AI/BI Dashboard

# Dataset
The project uses four CSV files :
- machines.csv
- production.csv
- quality_inspections.csv
- machine_downtime.csv 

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

# Reconciliation

`Bronze Records = Valid Silver Records + Rejected Silver Records`

# Key Learnings
- Implementing Medallion Architecture.
- Ingesting data using Databricks Auto Loader.
- Cleaning and validating data using PySpark.
- Building streaming tables and materialized views.
- Creating analytical datasets using SQL and PySpark.
- Implementing data quality and reconciliation checks.
- Orchestrating pipeline execution using Databricks Workflows.
- Developing interactive manufacturing dashboards.

# Project Structure
```text
Manufacturing_Production_and_Quality_Analytics/
│
├── Data/
│   ├── machine_downtime.csv
│   ├── machines.csv
│   ├── production.csv
│   └── quality_inspections.csv
│
├── Architecture/
│   └── Manufacturing_architecture.png
│
├── ETL_Pipeline/
│   ├── Manufacturing_Bronze_layer 
│   ├── Manufacturing_Silver_layer
│   └── Manufacturing_Gold_layer
│
├── Dashboard/
│   ├── Machine_Performance
│   ├── Production_Overview.png     
│   └── Quality_and_Downtime.png
│
├── Pipeline_Lineage/
│   └── Manufacturing_Pipeline_Lineage.png
│   
|
└── README.md
```
|

# Author
## Smaily P Fulzele
     





