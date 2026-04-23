# Personal Finance Data Platform

An end-to-end data engineering project that ingests public and synthetic personal finance transaction data, stores it in a bronze/silver/gold architecture, and serves analytics-ready datasets using a fully free and open-source stack.

## Why this project
Most portfolio projects stop at notebooks and dashboards. This project is designed to look more like a real data platform:
- historical backfill from a public dataset
- incremental daily loads from a synthetic generator
- Airflow orchestration
- MinIO object storage
- DuckDB transformations
- dbt models and tests
- Streamlit dashboard
- Dockerized local environment

## Architecture
```text
Public dataset + synthetic daily generator
            |
            v
       Raw landing zone
            |
            v
    Bronze Parquet in MinIO
            |
            v
  DuckDB + dbt silver/gold models
            |
            v
   Streamlit analytics dashboard
