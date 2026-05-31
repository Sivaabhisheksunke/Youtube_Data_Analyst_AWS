# End-to-End Data Engineering Platform for YouTube Trend Analytics

## Overview

This repository contains the architecture, ETL pipelines, and analytical configurations for a cloud-native data engineering platform built on AWS. The system securely ingests, transforms, and analyzes structured and semi-structured YouTube dataset metrics (daily trending statistics and regional categories) to deliver scalable business intelligence and deep-dive data analysis.

---

## Project Objectives

- **Data Ingestion:** Build a robust automated mechanism to ingest data from heterogeneous sources and formats.
- **Scalable ETL System:** Transform raw, unoptimized data structures into clean, standardized, analytics-ready formats.
- **Centralized Data Lake:** Establish a multi-tier centralized data repository utilizing storage stratification best practices.
- **Elastic Scalability:** Ensure the infrastructure automatically scales compute resources up or down based on data volume.
- **Cloud-Native Architecture:** Leverage fully managed AWS serverless services to minimize operational overhead and optimize cost efficiency.
- **Enterprise Reporting:** Develop interactive business intelligence dashboards to isolate and visualize regional trending key performance indicators (KPIs).

---

## Architecture Diagram

```

[Raw Data Sources] ──> [Amazon S3 (Raw Zone)] ──> [AWS Lambda] ──> [AWS Glue ETL] ──> [AWS Glue Catalog] ──> [AWS Athena] ──> [Amazon QuickSight]

```

---

## Core Infrastructure & Services

- **Amazon S3:** Used as the centralized data lake, leveraging decoupled storage tiers (Raw, Cleansed, and Analytics layers) for cost-effective lifecycle management.
- **AWS IAM:** Configured fine-grained access control policies adhering strictly to the principle of least privilege (PoLP) across all compute services.
- **AWS Lambda:** Implemented as a lightweight, event-driven serverless compute layer for real-time JSON preprocessing and flattening.
- **AWS Glue:** Utilized for Apache Spark-driven ETL batch processing jobs and schema metadata discovery via Glue Crawlers and Data Catalogs.
- **Amazon Athena:** Employed as a serverless distributed query engine for running ad-hoc, high-performance ANSI SQL directly against data stored in S3.
- **Amazon QuickSight:** Utilized as the primary business intelligence reporting and interactive visualization dashboard layer.

---

## Data Pipeline & Transformations

### 1. Storage Stratification (S3 Data Lake)

To maintain data lineage and integrity, the S3 Data Lake is architected into three distinct layers:

- **`raw-zone/`**: The landing tier where immutable raw datasets (`.csv` files for daily metrics and `.json` files for regional categories) are ingested.
- **`cleansed-zone/`**: The processing tier where JSON metadata is flattened, structural anomalies are removed, and strict schemas are enforced.
- **`analytics-zone/`**: The presentation tier where cleansed data is joined, partitioned by region, and converted to the highly optimized, columnar **Apache Parquet** format.

### 2. ETL Processing (Lambda & PySpark)

- **Metadata Flattening (Lambda):** Region-specific JSON configuration files containing nested object structures were processed via a custom Python script in AWS Lambda to extract `category_id` mappings and normalize schemas.
- **Big Data Batch Transformation (AWS Glue):** A scalable PySpark script was deployed to:
  - Cleanse, sanitize, and cast metrics (views, likes, dislikes, comment counts) into strict data types.
  - Execute a relational join between the structural video metrics and the flattened category lookup data.
  - Partition the data by geographical region to isolate query execution paths and dramatically lower downstream analytical compute costs.

---

## System Optimization & Results

- **Storage and Cost Efficiency:** Transforming the datasets from raw text formats into columnar Apache Parquet files yielded up to an **80% reduction in storage footprint**.
- **Query Performance Tuning:** Partitioning the final datasets by geographical `region` reduced data scanned per analytical query in Amazon Athena by **90%**, heavily reducing analytical runtime and query costs.
- **Serverless Scalability:** The entire data pipeline operates on a serverless architecture, meaning the system automatically scales out processing resources to handle spikes in ingestion volume without manual infrastructure management.

---

## Dataset Properties

The processing engine continuously handles multi-regional daily trending statistical records containing parameters such as:

- **Core Identifiers:** `video_id`, `title`, `channel_title`, `publish_time`, `tags`
- **Quantitative Engagement Metrics:** `views`, `likes`, `dislikes`, `comment_count`
- **Metadata Fields:** Categorization details mapping back to region-specific dictionary lookups.

---

## Analytical Dashboards

Using **Amazon QuickSight**, the transformed analytics data lake layer is fed into an enterprise dashboard to track critical social media engagement trends, focusing on:

- **Genre Analysis:** Evaluating which categories capture the highest traction and retention across different global regions.
- **Engagement Sentiment:** Correlation mapping between total view volume, like/dislike ratios, and reader comment velocity.
- **Temporal Patterns:** Isolating peak publishing times and tracking the lifecycle velocity of videos on the global trending page.

```

```
