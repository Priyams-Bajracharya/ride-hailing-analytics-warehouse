# Ride-Hailing Analytics Data Warehouse

An end-to-end data pipeline that takes raw ride-hailing transactional data and turns it into an analytics-ready data warehouse — from OLTP schema design through a full ETL pipeline into a star schema built for reporting.

## Architecture

**OLTP layer** (`sql/source_oltp_schema.sql`): a normalized (3NF) transactional schema — `locations`, `drivers`, `driver_licenses`, `passengers`, `payment_methods`, `vehicles`, `vehicle_assignments`, `promo_codes`, `trips`, `trip_cancellations`. Normalization avoids update anomalies (e.g. a driver's name lives in exactly one place), which is what an OLTP system is optimized for.

**Warehouse layer** (`sql/warehouse_schema.sql`): a star schema — `fact_trips` at the center, surrounded by dimension tables (`dim_date`, `dim_time`, `dim_driver`, `dim_passenger`, `dim_location`, `dim_payment_method`, `dim_promo_code`, `dim_vehicle`). Denormalized on purpose — analytical queries need to aggregate across millions of rows with few joins, which a normalized OLTP shape is bad at.

**ETL pipeline** (`etl/`):
1. **Extract** — pulls dimension and trip data from the OLTP layer, with incremental extraction support via a watermark
2. **Transform** — resolves OLTP natural keys into warehouse surrogate keys, computes derived fields (fare amount, duration, time bucket), and skips/logs rows that fail referential lookups instead of silently loading bad data
3. **Quality checks** — validates the transformed batch before anything touches the warehouse
4. **Load** — inserts into `fact_trips` with `ON CONFLICT DO NOTHING` for idempotent re-runs

Also included: a synthetic data generator and a loader/index performance testing tool (`etl/load_test_at_scale.py`), used to validate query performance with `EXPLAIN ANALYZE` as row counts scale up.

## Bug fixed
The pipeline initially failed on load with a `NOT NULL` constraint violation on `time_key`. The warehouse schema had added `time_key`/`dim_time` after the ETL code was originally written, and the transform/load logic was never updated to match — a schema drift issue. Fixed by computing `time_key` (a 15-minute bucket derived from `requested_at`) in `transform.py` and adding it to the `INSERT` in `load.py`.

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
1. Apply `sql/source_oltp_schema.sql` to set up the OLTP layer, and load `sql/rides_source.csv` if using the normalization path in `sql/oltp_normalization.sql`
2. Apply `sql/warehouse_schema.sql` to create the warehouse schema
3. Run `etl/generate_synthetic_data.py` to populate the OLTP layer with realistic sample data
4. Run `etl/pipeline.py --full-reload` to run the full ETL pipeline
5. Optionally run `etl/load_test_at_scale.py` to test loader/index performance at higher row counts
