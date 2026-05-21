# Local PySpark ETL Pipeline: YouTube Trending Analytics

## Overview
A local Data Engineering pipeline built with PySpark to extract, transform, and load (ETL) large-scale daily YouTube trending statistics. This project demonstrates distributed data processing concepts on a local machine, transforming raw, messy CSV data into clean, aggregated Parquet files optimized for downstream analytics.

## Tech Stack
* **Language:** Python 3
* **Data Processing:** PySpark, Spark SQL
* **Environment:** Jupyter Notebook, Linux Virtual Environment
* **Storage Format:** Parquet

## Pipeline Architecture
1. **Extract:** Ingested regional CSV datasets (US, GB) handling edge cases like multiline text and escaped quotes that break standard CSV parsers.
2. **Transform:** Sanitized text columns using regex, enforced strict schema types, and pruned corrupted columns.
3. **Aggregate:** Utilized Spark SQL to group data by region and channel, calculating top-performing entities.
4. **Load:** Exported the final cleaned datasets and aggregated metrics to compressed **Parquet** format for efficient storage and fast querying.