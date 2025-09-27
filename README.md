AWS Data Lake & Warehouse Migration

This project demonstrates the migration of an on-premise data warehouse into a modern AWS cloud-based data lake and warehouse architecture. Using a simulated retail sales dataset, it showcases how raw data can be ingested, transformed, modeled, and loaded into a data warehouse for analytics.

The pipeline follows the Data Lake → Data Warehouse → Analytics model, ensuring scalability, cost efficiency, and fast query performance.

📌 Architecture


(S3 → Glue → PySpark → Redshift → Athena)

🔹 Key Features

Data Ingestion: Raw CSV files staged in Amazon S3 as the central data lake.

Transformation: PySpark jobs clean, normalize, and aggregate data; optimized with Parquet + partitioning.

Data Modeling: Implemented star schema (fact_sales, dim_customer, dim_product).

Loading: Curated datasets loaded into Amazon Redshift for enterprise reporting.

Analytics: Used Athena and Redshift SQL queries for insights like revenue trends and churn.

Automation: Includes AWS Glue job script and Airflow DAG for orchestration.

🛠️ Tech Stack

AWS Services: S3, Glue, Redshift, Athena

Processing: Apache Spark (PySpark)

Programming: Python, SQL

Data Modeling: Star schema (fact/dim design)

Workflow & CI/CD: Airflow, GitLab
