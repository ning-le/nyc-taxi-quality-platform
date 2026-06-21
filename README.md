# NYC Taxi Quality Platform

A lightweight data quality and backfill platform built on top of the official NYC TLC taxi trip records.

## Project Background

NYC TLC publicly releases taxi trip records that include pickup/dropoff timestamps, location IDs, trip distance, fare amount, total amount, and payment type.

In a real offline data pipeline, trip data usually needs to pass basic quality checks before it is consumed by downstream dashboards and analytics jobs.

This project simulates that scenario by building a small data quality platform that supports:

- configurable data quality rules
- daily task execution
- run history tracking
- rerun
- backfill

## Data Source

Official public datasets:

- NYC TLC Trip Record Data
- Taxi Zone Lookup Table

Reference:
- https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

## Features

- Run daily quality checks on sampled NYC taxi trip data
- Validate key fields with configurable rules
- Store task run history in SQLite
- Store rule-level results for failure analysis
- Support rerun by historical run ID
- Support date-range backfill

## Current Rules

- `not_null`
- `non_negative`
- `fk_exists`
- `row_count_fluctuation`

## Project Structure

```text
nyc-taxi-quality-platform/
├─ app/
│  ├─ cli.py
│  ├─ config/
│  │  └─ loader.py
│  ├─ core/
│  │  ├─ checks.py
│  │  └─ runner.py
│  └─ db/
│     ├─ db_utils.py
│     └─ init_db.py
├─ configs/
│  ├─ tasks.yaml
│  └─ rules.yaml
├─ data/
│  ├─ raw/
│  └─ sample/
├─ db/
├─ logs/
├─ scripts/
│  └─ make_sample.py
└─ README.md