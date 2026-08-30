# Ride-Hailing Analytics Data Warehouse

A data warehouse built from a flat ride-hailing dataset — normalized into a transactional OLTP schema, then modeled into a star schema for analytics, with tooling to validate loader performance at scale.

> **Context:** This project was originally developed as coursework during the Leapfrog Connect Data Engineering bootcamp, in a shared course repository. This repo pulls together my own submitted work into a standalone project. A couple of instructor-provided tools (noted below) are included as-is since they're part of how the project runs.

## What it does
- **OLTP normalization** (`sql/oltp_normalization.sql`, my own work): cleaned and normalized the raw `rides.csv` dataset into a **5-table OLTP schema** — `locations`, `drivers`, `passengers`, `payment_methods`, `trips` — including name cleanup and deduplication logic
- **Star schema design** (`sql/warehouse_schema.sql`, my own work): `fact_trips` plus dimension tables (`dim_date`, `dim_time`, `dim_driver`, `dim_passenger`, `dim_location`, `dim_payment_method`, `dim_promo_code`, `dim_vehicle`)
- **ETL pipeline** (`etl/`, my own work): extract → transform → quality checks → load, moving data from the OLTP layer into the warehouse
- **Synthetic data generation** (`etl/generate_synthetic_data.py`) and **scale/index testing** (`etl/load_test_at_scale.py`) — instructor-provided course tooling, included here to reproduce the full pipeline and demonstrate `EXPLAIN ANALYZE`/indexing behavior at up to 1M rows

## Structure
```
etl/            ETL pipeline scripts + data generation/scale-testing tools
sql/            Schema definitions, source data, and query submissions
docs/           Assignment context
```

## Stack
Python, PostgreSQL, Pandas, Faker

## Setup
```
pip install -r requirements.txt
cp .env.example .env   # fill in your PostgreSQL credentials
```
1. Apply `sql/oltp_normalization.sql` (or load `sql/rides_source.csv` into a `rides` staging table first, per the script's INSERT logic) to set up the OLTP layer
2. Apply `sql/warehouse_schema.sql` to create the warehouse schema
3. Run `etl/pipeline.py` to move data through the ETL pipeline
4. Optionally run `etl/generate_synthetic_data.py` for a larger synthetic dataset, or `etl/load_test_at_scale.py` to test loader/index performance at up to 1M rows

## Credits
`etl/generate_synthetic_data.py` and `etl/load_test_at_scale.py` were written by the bootcamp instructor as course tooling for generating test data and demonstrating index performance; everything else reflects my own submitted coursework.
