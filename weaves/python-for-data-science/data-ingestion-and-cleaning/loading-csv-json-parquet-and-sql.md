---
id: e23a0ef5-8ebe-5b5c-8c1b-3be5addff24a
slug: loading-csv-json-parquet-and-sql
title: Load CSV, JSON, Parquet, and SQL
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/data-ingestion-and-cleaning/loading-csv-json-parquet-and-sql
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-io
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: IO Tools (text, CSV, HDF5, Parquet, SQL)'
    url: https://pandas.pydata.org/docs/user_guide/io.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: py-sqlite3
    publisher: Python Software Foundation
    title: 'Python 3 Standard Library: sqlite3 - DB-API 2.0 interface for SQLite databases'
    url: https://docs.python.org/3/library/sqlite3.html
    accessed: "2026-12-09"
    license: PSF-2.0
---

# Load CSV, JSON, Parquet, and SQL

## In plain words

**Data ingestion** loads persistent files or remote query results into in-memory pandas `DataFrame` tables while preserving schemas, encodings, and leading zeros. Match the reader to the source's schema model: text readers (`read_csv` and `read_json`) take explicit column `dtype` mappings at load time rather than relying on type inference, `read_parquet` reads the typed schema already stored inside the file and selects needed columns via `columns=[...]`, and `read_sql_query` pulls typed query results from a database engine. [src:pandas-io]

Text formats like CSV and JSON are human-readable and widely supported, yet CSV stores no type metadata so readers infer types on every load. In `read_csv`, `dtype={"zip_code": "string"}` sets column types, `parse_dates=["created_at"]` parses date strings, `na_values=["N/A", "-"]` adds custom missing markers, and `usecols` loads only listed columns; for JSON files, `read_json` accepts `dtype` and `convert_dates`, while `pd.json_normalize` flattens nested JSON API payloads into flat columns. [src:pandas-io]

For intermediate tables, **Apache Parquet** (`df.to_parquet` / `pd.read_parquet`) stores columns separately with compression and a typed schema inside the file, so you select requested columns directly with `columns=[...]` from the stored schema rather than passing a `dtype` map. When data lives in a relational database, `pd.read_sql_query` executes parameterized SQL queries on the database engine first so only matching rows enter Python memory. [src:pandas-io] [src:py-sqlite3]

## Picture

```quarry-visual
caption: Route CSV or JSON, Parquet, and SQL sources into a DataFrame using each format's schema path. [src:pandas-io]
alt: Left-to-right flowchart showing CSV or JSON passing through Explicit dtypes, Parquet passing through Stored schema plus columns selection, and SQLite or SQL passing through SQL query filters and pandas dtype inference, all producing a Typed DataFrame.
text: Text readers take explicit column dtypes at load time, Parquet reads its stored schema with column selection (`columns=[...]`), and SQL sources apply any filters written in the SQL query on the database engine while pandas infers the result's dtypes by default. [src:pandas-io] [src:py-sqlite3]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Csv[CSV / JSON] --> Parse[Explicit dtypes] --> Df[Typed DataFrame]
        Pq[Parquet] --> Proj[Stored schema + columns] --> Df
        Sql[(SQLite / SQL)] --> Query[SQL query filters + pandas dtype inference] --> Df
    title: Multi-source ingestion pipeline
  alt: 'Flowchart with three separate paths into Typed DataFrame: CSV / JSON via Explicit dtypes, Parquet via Stored schema + columns, and SQLite / SQL via SQL query filters and pandas dtype inference.'
```

![Flowchart with three separate paths into Typed DataFrame: CSV / JSON via Explicit dtypes, Parquet via Stored schema + columns, and SQLite / SQL via SQL query filters and pandas dtype inference.](./assets/diagrams/loading-csv-json-parquet-and-sql-picture-1.svg)

## Why it works

Every raw CSV row starts as plain text characters on disk, so type inference turns all-digit ZIP codes like `02138` into integer `2138`, mixes numbers with text in `object` columns, and leaves ISO timestamps as strings. [src:pandas-io] Filtering rows in SQL or projecting specific columns from Parquet loads only the selected subset into Python memory.

## The rule

Use `dtype` and `parse_dates` with `pd.read_csv`, use `dtype` and `convert_dates` with `pd.read_json`, flatten nested API JSON with `pd.json_normalize`, pass `params` to `pd.read_sql_query`, and store cleaned intermediate tables in Parquet. [src:pandas-io] [src:py-sqlite3]

## How to do it

1. Pass explicit `dtype` for identifier columns (such as ZIP codes, SKUs, or account IDs) and `parse_dates` in `pd.read_csv` (or `convert_dates` in `pd.read_json`). [src:pandas-io]
2. Flatten nested dictionary records returned by web APIs with `pd.json_normalize(payload, sep="_")`. [src:pandas-io]
3. Query relational tables with `pd.read_sql_query(sql, conn, params=...)`, using placeholders instead of string formatting so parameter values are bound separately from SQL syntax. [src:py-sqlite3]
4. Persist cleaned tables with `df.to_parquet(path, index=False)` and read back only required columns via `pd.read_parquet(path, columns=[...])`. [src:pandas-io]
5. For multi-gigabyte CSVs that exceed available RAM, pass a chunk size such as `chunksize=100_000` (example setting) to `pd.read_csv` and aggregate chunk by chunk. [src:pandas-io]

## Worked example

```quarry-example
- id: python-for-data-science/data-ingestion-and-cleaning/loading-csv-json-parquet-and-sql/csv-and-sqlite-ingest
  title: Preserve leading zeros in CSV and query SQLite with bound parameters
  code: |-
    import io
    import sqlite3
    import pandas as pd

    raw_csv = "zip_code,orders,day\n02138,12,2026-11-01\n07030,9,2026-11-02\n"
    df_csv = pd.read_csv(
        io.StringIO(raw_csv),
        dtype={"zip_code": "string"},
        parse_dates=["day"],
    )

    conn = sqlite3.connect(":memory:")
    df_csv.to_sql("daily_orders", conn, index=False)
    filtered = pd.read_sql_query(
        "SELECT zip_code, orders FROM daily_orders WHERE orders >= ?",
        conn,
        params=(10,),
    )
    print("zip0:", df_csv.loc[0, "zip_code"], "day_is_dt:", pd.api.types.is_datetime64_any_dtype(df_csv["day"]))
    print(filtered.to_dict("records"))
  stdin: ""
  output: |
    zip0: 02138 day_is_dt: True
    [{'zip_code': '02138', 'orders': 12}]
  text: 'Passing `dtype={"zip_code": "string"}` keeps the leading zero in `''02138''` intact, `parse_dates` parses `day` as a datetime column, and the parameterized SQL query filters rows inside SQLite before returning a DataFrame. [src:pandas-io] [src:py-sqlite3]'
```

## Trace

```quarry-trace
caption: Compare four common data storage formats for Python pipelines [src:pandas-io]
columns:
- Format
- Keeps dtypes?
- Best use
rows:
- cells:
  - CSV (`.csv`)
  - No (plain text)
  - Small raw exports and human inspection
  text: Read ID columns as strings to preserve leading zeros, and configure missing-value handling when an ID can match a missing-value marker (`na_values` adds markers; use `keep_default_na=False` when default markers like `NA` are valid IDs). [src:pandas-io]
- cells:
  - JSON / JSONL
  - Basic JSON types
  - Nested web API responses and event logs
  text: Use `lines=True` for JSON Lines streams, `convert_dates` in `read_json`, and `json_normalize` for nested objects. [src:pandas-io]
- cells:
  - Parquet (`.parquet`)
  - Yes (typed schema)
  - Columnar reads and cleaned pipeline artifacts
  text: Supports column projection (`columns=[...]`) and columnar compression. [src:pandas-io]
- cells:
  - SQL table (SQLite/Postgres)
  - Yes (table schema)
  - Filtering and joining large persistent tables before load
  text: Push `WHERE` and `GROUP BY` down to SQL with `params` placeholders. [src:py-sqlite3]
```

## The trap

Omitting `dtype` when loading a CSV strips leading zeros from ZIP codes (`02138` becomes integer `2138`) and turns a numeric column containing a stray text value like `'TBD'` into an `object` column (and can raise `DtypeWarning` on chunked reads). Likewise, interpolating user variables into SQL with f-strings (`f"WHERE city = '{city}'"`) lets values alter SQL syntax or break on embedded apostrophes; pass `params` to `read_sql_query` instead. [src:pandas-io] [src:py-sqlite3]

## Quick checks

```quarry-quick
- id: python-for-data-science/data-ingestion-and-cleaning/loading-csv-json-parquet-and-sql/qc-zip-leading-zero
  q: A CSV column `postal` holds values like `02138` and `01002`. What happens if you call `pd.read_csv(path)` without `dtype`, and how do you fix it?
  a: 'pandas infers integers and drops the leading zeros (`2138`, `1002`); fix it by passing `dtype={"postal": "string"}`.'
  why: CSV files store no column types, so all-digit codes are parsed as integers unless declared as strings explicitly.
  cite: pandas-io
- id: python-for-data-science/data-ingestion-and-cleaning/loading-csv-json-parquet-and-sql/qc-parquet-advantage
  q: Give two reasons why Parquet is used over CSV for saving cleaned intermediate datasets.
  a: Parquet stores a typed schema with the data and lays out values in compressed columnar blocks so readers can load only requested columns.
  why: Reading a typed columnar format avoids re-parsing CSV text and projecting only needed columns skips reading unused columns from disk (exact pandas extension-dtype round-tripping depends on the writer and reader).
  cite: pandas-io
- id: python-for-data-science/data-ingestion-and-cleaning/loading-csv-json-parquet-and-sql/qc-sql-params
  q: Why should `pd.read_sql_query` receive filter values through its `params` argument instead of Python f-strings?
  a: The database driver binds each `params` entry as a data value rather than SQL syntax, keeping bound values from altering the SQL statement and handling embedded apostrophes as literal text.
  why: Interpolating strings directly into SQL text can break quoting or execute unintended SQL clauses.
  cite: py-sqlite3
```
