# 🚚 Logistics Fleet & Delivery Performance Analytics

An end-to-end Data Engineering and Analytics project built using Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, Medallion Architecture, Databricks Workflows and an AI/BI Dashboard.


# Table of Contents

-  [Project Overview](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#-project-overview)
-  [Business Problem and Objectives](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#-business-problem-and-objectives)
-  [Dataset](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#-dataset)
-  [Solution Architecture](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#%EF%B8%8F-solution-architecture)
-  [Medallion Architecture](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#%EF%B8%8F-medallion-architecture)
-  [Pipeline Dependency Graph](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#pipeline-dependency-graph)
-  [Tech Stack](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#%EF%B8%8F-tech-stack)
-  [Pipeline Orchestration](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#-pipeline-orchestration-databricks-workflows)
-  [Dashboard](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#dashboard-development)
-  [Key Insights](https://github.com/Smaily-Pandit01/Data_Engineering_Project/new/main/Logistics_Fleet_and_Delivery_Performance_Analytics#-key-insights)

# 📌 Project Overview

A courier company delivers parcels from three hubs in Delhi, Mumbai and Bengaluru. It uses bikes, vans and trucks, and its drivers deliver on city and intercity routes. Drivers, vehicles, routes and deliveries are recorded in four separate CSV files

This project builds an automated data pipeline to ingest these files, clean and validate the records, generate delivery and fleet analytics, orchestrate processing, and deliver the results through a dashboard.

# 🎯 Business Problem and Objectives

## Business Problem

The company frequently misses promised delivery times due to poor route planning, driver performance issues, and vehicle problems. Manual data management makes it difficult to track delivery performance.

Source data also contains duplicates, missing identifiers, invalid timestamps, and incorrect values, affecting reporting accuracy.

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

# 📂 Dataset

The project uses four synthetic CSV files containing delivery and fleet information from January to June 2026 across Delhi, Mumbai, and Bengaluru.

| Source file | Rows | Columns | Description |
|---|---|---|---|
| `drivers.csv` | 47 | 7 | Driver master information |
| `vehicles.csv` | 38 | 8 | Fleet of bikes, vans and trucks |
| `routes.csv` | 25 | 7 | Delivery routes from each hub |
| `deliveries.csv` | 4440 | 10 | Delivery records with promised and actual times |


# 🏗️ Solution Architecture

The project follows the Medallion Architecture, where data is organized into three layers: Bronze, Silver, and Gold. Each layer improves the quality and usability of the data.

The raw CSV files are first ingested into the Bronze layer. In the Silver layer, data is cleaned, standardized, and validated to ensure accuracy and consistency.

The processed data is then transformed into Gold tables for delivery, route, driver, and vehicle performance analysis.

Databricks Lakeflow SDP manages the data pipeline, while Databricks Workflows handles scheduling and orchestration. Finally, the Databricks AI/BI Dashboard uses the Gold tables to present business insights through visualizations.

<img width="894" height="475" alt="Architecture" src="https://github.com/user-attachments/assets/562b3efc-e33f-4e33-a087-92dc088dbf9e" />

# ⚙️ Medallion Architecture

The project follows the Medallion Architecture follows by three layers :

### 1 . Bronze Layer: Raw Data Ingestion

- Ingested four CSV source files from the Databricks landing volume using Auto Loader.
- Used Spark Structured Streaming ("cloudFiles") for incremental data ingestion.
- Read CSV files with headers while preserving original source values.
- Disabled automatic column type inference.
- Added "ingestion_timestamp" to track data ingestion time.
- Added "source_file_name" to identify the source file.
- Stored the ingested data as four Delta streaming tables in the Bronze layer.

**Bronze table mapping :**

| Source file | Target table | 
|---|---|
| `drivers.csv` | bronze_drivers | 
| `vehicles.csv` | bronze_vehicles |
| `routes.csv` | bronze_routes |
| `deliveries.csv` | bronze_deliveries |

### 2 . Silver Layer: Cleansing and Validation

- Created validated staging tables from Bronze tables for all four source files.
- Trimmed text columns and standardized casing.
- Converted dates, timestamps, and numeric columns into appropriate data types.
- Identified duplicate business keys.
- Applied data validation rules to identify incorrect records.
- Added `record_status` and `validation_reason` columns.
- Separated valid and rejected records into different tables.
- Stored valid records with `record_status = VALID`.
- Stored rejected records with `record_status = REJECTED` and `rejected_timestamp`.
- Ensured data reconciliation: Bronze Records = Valid Records + Rejected Records.

**Valid Tables :**

- `silver_drivers`
- `silver_vehicles`
- `silver_routes`
- `silver_deliveries`

**Rejected Tables :**

- `silver_drivers_rejected`
- `silver_vehicles_rejected`
- `silver_routes_rejected`
- `silver_deliveries_rejected`

### 3 . Gold Layer: Delivery and Fleet Analytics

Created Four analytical tables to generate meaningful business insights :

| Table | Purpose | 
|---|---|
| `gold_delivery_performance` | On-time and late deliveries and delay reasons by day, hub and route type | 
| `gold_route_performance` | Delays, failures and transit time for each route |
| `gold_driver_performance` | Deliveries, delays and distance for each driver |
| `gold_vehicle_performance` | Deliveries, delays, breakdowns and load for each vehicle |

# 📈 Pipeline Dependency Graph

The following image shows the pipeline graph and the dependencies between Bronze, Silver, and Gold datasets.

<img width="919" height="624" alt="Pipeline lineage" src="https://github.com/user-attachments/assets/a06cb4ee-66c5-4224-a33e-f7c2967d5532" />

# ⚒️ Tech Stack

- **Platform** :Databricks
- **Processing** : Python, PySpark
- **Storage** : Delta Lake
- **Architecture** : Medallion: Bronze, Silver, Gold
- **Pipeline** : Lakeflow Spark Declarative Pipelines
- **Orchestration** : Databricks Workflows
- **Reporting** : Databricks AI/BI Dashboard or PowerBI
  
# 🔄 Pipeline Orchestration: Databricks Workflows

Databricks Workflows is used to orchestrate pipeline execution.

The workflow includes :

- **Pipeline Execution :** Runs the Lakeflow Spark Declarative Pipeline.
- **Data Validation :** Runs validation checks after successful pipeline execution.
-  **Exehucution Confirmation :** Confirms successful completion of pipeline and validation tasks.

# 📊 Dashboard Development 

Developed a three-page interactive **Fleet & Delivery Performance Dashboard using Databricks AI/BI Dashboard**

## Page 1: Delivery Overview

<img width="1619" height="833" alt="1  Delivery overview" src="https://github.com/user-attachments/assets/ed7e1430-9f14-48af-a1f7-bd5a708ee900" />

**Key Performance Indicators :**

- Total Deliveries : 4.29K
- On-time Rate % : 74.84 %
- Late Deliveries : 1.05K
- Average Delay Minutes : 231.28 minutes

**Visualizations :**

- Daily on-time rate trend
- Late deliveries by hub
- Delay reasons (from the delayed_by columns)
- On-time rate for city and intercity routes

## Page 2: Routes and Drivers

<img width="1617" height="865" alt="2  Routes and Drivers" src="https://github.com/user-attachments/assets/e720d2f4-8f72-439e-9d4b-96981103bda1" />

**Key Performance Indicators :**

- Total Routes : 24
- Lowest Route On-time Rate % : 32.31
- Total Drivers : 40
- Drivers Below 70% On-time : 9


**Visualizations :**

- On-time rate by route
- Average delay minutes by route
- Driver ranking by on-time rate
- On-time rate by driver experience

## Page 3: Vehicles and Fleet

<img width="1868" height="838" alt="3  Vehicle and Fleet" src="https://github.com/user-attachments/assets/c6b3ad36-9970-449a-b38d-01de9cc53962" />

**Key Performance Indicators :**

- Total Vehicles : 32
- Breakdown Delays : 207
- On-time Rate % : 74.84 %
- Average Load Utilization % : 42.05 %


**Visualizations :**

- On-time rate by vehicle type
- Breakdown delays by vehicle
- Load utilization by vehicle
- Late deliveries by vehicle type

# 💡 Key Insights

- Overall on-time delivery performance was 74.8%.
- Approximately 1.05K deliveries were identified as late.
- Mumbai recorded the highest number of late deliveries among the hubs.
- Traffic was the leading recorded reason for delivery delays.
- Nine drivers had an on-time delivery rate below 70%.
- Average vehicle load utilization was 42.1%.
- Van deliveries recorded the highest late delivery volume among vehicle types.

# Author
**Smaily P Fulzele**

Data Analyst | Data Engineering | Python 
SQL | PySpark | Databricks

















