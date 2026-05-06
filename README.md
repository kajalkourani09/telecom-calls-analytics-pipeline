# Telecom Calls Analytics Pipeline using BigQuery

## Project Overview

This project is an end-to-end telecom data engineering pipeline built using **Python**, **Google BigQuery**, and **BigFrames**. The pipeline follows a **Bronze-Silver-Gold architecture** to transform telecom call-level data into clean, optimized, business-ready KPI tables.

The main goal of this project is to process raw telecom call records, clean and standardize them in the Silver layer, and then aggregate them into Gold-layer metrics that can be used for dashboards, reporting, and business analysis.

---

## Architecture

```mermaid
flowchart TD
    A[Source Telecom Call Data] --> B[Bronze Layer]
    B --> C[Silver Layer]
    C --> D[Gold Layer]
    D --> E[BI Dashboard / Reporting / SQL Analysis]

    B1[telecom_data_transformed<br/>Raw or transformed telecom call records] --> B
    C1[telecom_calls_silver_v1<br/>Cleaned, typed, partitioned, clustered data] --> C
    D1[telecom_calls_gold_v1<br/>Aggregated daily KPIs by date, region, and plan type] --> D
```

### Architecture Flow

```text
Source Telecom Data
        |
        v
+-----------------------------+
| Bronze Layer                |
| telecom_data_transformed    |
| Raw/transformed call data   |
+-----------------------------+
        |
        v
+-----------------------------+
| Silver Layer                |
| telecom_calls_silver_v1     |
| Cleaned and typed data      |
| Partitioned by call_date    |
| Clustered by region, plan   |
+-----------------------------+
        |
        v
+-----------------------------+
| Gold Layer                  |
| telecom_calls_gold_v1       |
| Daily telecom KPIs          |
| Grouped by date, region,    |
| and plan_type               |
+-----------------------------+
        |
        v
+-----------------------------+
| Dashboard / Reporting       |
| Looker Studio / BigQuery    |
| Business KPI Analysis       |
+-----------------------------+
```

---

## Technology Stack

- Python
- Google BigQuery
- BigFrames / `bigframes.pandas`
- Google Cloud BigQuery Python Client
- Jupyter Notebook
- BigQuery Partitioning
- BigQuery Clustering
- Medallion Architecture: Bronze, Silver, Gold

---

## Project Structure

```text
telecom-calls-analytics-pipeline/
│
├── telecom_calls_silver_layer.ipynb   # Creates cleaned Silver layer table
├── telecom_calls_gold.ipynb           # Creates aggregated Gold KPI table
├── README.md                          # Project documentation
└── architecture/                      # Optional folder for architecture images
```

---

## Dataset Description

The project works with telecom call records containing fields such as:

| Column | Description |
|---|---|
| `call_id` | Unique identifier for each telecom call record |
| `customer_id` | Unique identifier for the customer |
| `driver_id` | Identifier included in the source data |
| `call_date` | Timestamp/date of the call |
| `duration_seconds` | Call duration in seconds |
| `call_type` | Type/category of call |
| `data_usage_mb` | Data usage in megabytes |
| `region` | Customer or network region |
| `plan_type` | Customer subscription plan type |

---

## Layer 1: Bronze Layer

The Bronze layer acts as the input layer for the pipeline.

```python
BRONZE = "mythic-aloe-457912-d5.telecom_db.telecom_data_transformed"
```

This table stores the source telecom call-level records. In this project, the Bronze table is used as the starting point for creating the Silver layer.

---

## Layer 2: Silver Layer

The Silver layer creates a cleaned and standardized version of the telecom call data.

```python
SILVER = "mythic-aloe-457912-d5.telecom_db.telecom_calls_silver_v1"
```

### Silver Layer Transformations

The Silver notebook performs the following operations:

1. Reads the Bronze table from BigQuery.
2. Removes rows with missing critical fields.
3. Converts columns into correct data types.
4. Creates a BigQuery Silver table with defined schema.
5. Applies partitioning and clustering for performance optimization.
6. Writes the cleaned data to BigQuery.

### Cleaning Logic

Rows are removed if the following important fields are missing:

```python
.dropna(subset=["call_id", "duration_seconds", "data_usage_mb"])
```

These fields are required for accurate KPI calculations in the Gold layer.

### Data Type Standardization

```python
.assign(
    call_date=lambda df: bf.to_datetime(df["call_date"]),
    duration_seconds=lambda df: df["duration_seconds"].astype("Int64"),
    data_usage_mb=lambda df: df["data_usage_mb"].astype("Float64"),
)
```

This ensures that date, duration, and usage columns are stored in analytical-friendly formats.

### Silver Table Schema

| Column | Data Type |
|---|---|
| `call_id` | STRING |
| `customer_id` | STRING |
| `driver_id` | STRING |
| `call_date` | TIMESTAMP |
| `duration_seconds` | INT64 |
| `call_type` | STRING |
| `data_usage_mb` | FLOAT64 |
| `region` | STRING |
| `plan_type` | STRING |

### Silver Table Optimization

The Silver table is optimized using:

- **Partitioning:** by `call_date`
- **Clustering:** by `region` and `plan_type`

This improves query speed and reduces BigQuery scan cost when filtering by date, region, or plan type.

---

## Layer 3: Gold Layer

The Gold layer creates business-level aggregated KPIs from the cleaned Silver table.

```python
GOLD_TB = "mythic-aloe-457912-d5.telecom_db.telecom_calls_gold_v1"
```

### Gold Layer Purpose

The Gold layer summarizes telecom usage data by:

- Date
- Region
- Plan type

Instead of analyzing individual call records, the Gold table provides daily KPI summaries that are ready for dashboards and reports.

### Gold Table Schema

| Column | Data Type | Description |
|---|---|---|
| `date` | DATE | Call date |
| `region` | STRING | Region of telecom activity |
| `plan_type` | STRING | Customer plan type |
| `total_calls` | INT64 | Total number of calls |
| `avg_duration` | FLOAT64 | Average call duration in seconds |
| `total_duration` | INT64 | Total call duration in seconds |
| `avg_data_mb` | FLOAT64 | Average data usage in MB |
| `total_data_mb` | FLOAT64 | Total data usage in MB |

### Gold Layer Aggregation Logic

```python
.groupby(["date", "region", "plan_type"])
.agg(
    total_calls=("call_id", "count"),
    avg_duration=("duration_seconds", "mean"),
    total_duration=("duration_seconds", "sum"),
    avg_data_mb=("data_usage_mb", "mean"),
    total_data_mb=("data_usage_mb", "sum"),
)
```

### KPIs Generated

| KPI | Meaning |
|---|---|
| `total_calls` | Number of calls per day, region, and plan type |
| `avg_duration` | Average duration of calls |
| `total_duration` | Total call duration |
| `avg_data_mb` | Average data usage |
| `total_data_mb` | Total data usage |

### Gold Table Optimization

The Gold table is optimized using:

- **Partitioning:** by `date`
- **Clustering:** by `region` and `plan_type`

This makes the Gold table efficient for dashboard queries and business reporting.

---

## End-to-End Workflow

1. Load telecom call-level data from the Bronze BigQuery table.
2. Clean the data by removing incomplete rows.
3. Standardize data types for dates, duration, and usage metrics.
4. Store the cleaned data in the Silver BigQuery table.
5. Optimize the Silver table using partitioning and clustering.
6. Read the Silver table for business-level aggregation.
7. Group the data by date, region, and plan type.
8. Calculate telecom KPIs such as total calls, average duration, and total data usage.
9. Store the final aggregated metrics in the Gold BigQuery table.
10. Use the Gold table for reporting, dashboarding, and business analysis.

---

## Business Use Cases

This project can help a telecom company answer questions such as:

- Which region has the highest number of calls?
- Which plan type generates the most data usage?
- What is the average call duration by region?
- How does telecom usage change over time?
- Which customer plans are more active?
- Which regions may require additional network capacity?

---

## Example Business Output

| date | region | plan_type | total_calls | avg_duration | total_data_mb |
|---|---|---|---:|---:|---:|
| 2026-05-01 | North | Premium | 1200 | 185.4 | 8400.5 |
| 2026-05-01 | South | Basic | 900 | 132.7 | 4200.8 |
| 2026-05-02 | West | Unlimited | 1500 | 210.2 | 12000.9 |

---

## How to Run the Project

### Prerequisites

Before running the notebooks, make sure you have:

- A Google Cloud project
- BigQuery enabled
- Access to the `telecom_db` dataset
- Python installed
- Jupyter Notebook or Google Colab
- Required Python libraries installed

### Required Libraries

```bash
pip install google-cloud-bigquery bigframes pandas
```

### Run Order

Run the notebooks in this order:

```text
1. telecom_calls_silver_layer.ipynb
2. telecom_calls_gold.ipynb
```

The Silver notebook must run first because the Gold notebook depends on the Silver table.

---

## Key Learning Outcomes

Through this project, I practiced:

- Designing a Bronze-Silver-Gold data architecture
- Building BigQuery-based data pipelines
- Cleaning and standardizing telecom data
- Creating partitioned and clustered analytical tables
- Performing KPI aggregation using Python and BigFrames
- Preparing business-ready datasets for dashboards and reporting

---

## Interview Explanation

I built an end-to-end telecom analytics pipeline on Google Cloud using Python, BigQuery, and BigFrames. The project follows a Bronze-Silver-Gold architecture. The Bronze layer contains the source telecom call records. In the Silver layer, I cleaned the data by removing incomplete rows, casting columns into correct data types, and storing the result in a partitioned and clustered BigQuery table. In the Gold layer, I aggregated the cleaned data into daily KPIs grouped by date, region, and plan type. The final Gold table calculates total calls, average call duration, total call duration, average data usage, and total data usage. This Gold table is ready for dashboarding, reporting, and business analysis.

---

## Resume Bullet Points

- Built an end-to-end telecom analytics pipeline using Python, Google BigQuery, and BigFrames following Bronze-Silver-Gold architecture.
- Cleaned and standardized telecom call records by handling missing values and converting fields into proper analytical data types.
- Designed optimized BigQuery Silver and Gold tables using date partitioning and clustering by region and plan type.
- Created Gold-layer business KPIs including total calls, average call duration, total duration, average data usage, and total data usage.
- Prepared dashboard-ready telecom usage metrics for regional performance analysis, plan-level usage analysis, and business reporting.

---

## Future Enhancements

Possible improvements for this project include:

- Add a Bronze ingestion notebook for loading raw CSV files into BigQuery.
- Build a Looker Studio dashboard on top of the Gold table.
- Add data quality checks for duplicate call IDs and invalid durations.
- Automate the pipeline using Cloud Composer or Cloud Scheduler.
- Add incremental loading instead of replacing the full table.
- Add unit tests for transformation logic.

---

## Author

**Kajal Kourani**

