# YouTube Trending Data ETL Pipeline

## Overview
A robust Data Engineering pipeline that ingests, cleans, and transforms raw YouTube trending data from multiple regions (US & GB). Built with **Apache Spark (PySpark)**, this project demonstrates how to handle messy web-scraped CSV data, perform distributed SQL aggregations, and optimize data storage for analytics.

## Tech Stack
* **Data Processing:** Apache Spark (PySpark)
* **Querying:** Spark SQL
* **Data Formats:** Multiline CSV (Ingestion), Parquet (Export)

## Architecture & Data Flow

1. **Data Ingestion:** 
   * Reads massive, multi-line CSV files containing YouTube trending statistics.
   * Dynamically appends geographic `region` tags to separate datasets before unioning them into a single, unified DataFrame.
2. **Data Cleaning & Transformation:** 
   * Handles corrupted records by dropping rows missing critical dimensional keys.
   * Utilizes PySpark String functions (`regexp_replace`, `trim`, `lower`) to sanitize video titles and tags.
   * Casts string-based numerical columns (views, likes) into proper `Long` formats.
   * Performs column pruning to drop unneeded, heavy text columns (like video descriptions) to optimize processing memory.
3. **Aggregation (Spark SQL):** 
   * Registers the cleansed DataFrame as a temporary SQL view.
   * Executes a SQL query to identify the top 10 channels globally based on total views, total likes, and distinct trending videos.
4. **Data Export:** 
   * Exports both the granular cleansed dataset and the aggregated metrics tables into **Parquet** format, reducing file size and drastically improving read-speeds for downstream BI tools.

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/tarun-kandpal-05/youtube-trending-etl.git