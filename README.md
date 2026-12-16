# LinkedIn & Indeed AI/ML Job Postings Dataset (2025)

> Real-world AI & Machine Learning job descriptions, companies, locations, and skills from LinkedIn & Indeed — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,551-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,551` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/linkedin-indeed-ai-ml-job-postings-2025/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `merged_jobs.parquet` | 1,551 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/linkedin-indeed-ai-ml-job-postings-2025/r |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `merged_jobs.parquet` | 1,551 | 0.03 MB | link, title, company, location, date |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/linkedin-indeed-ai-ml-job-postings-2025/releases/download/v2026.12/merged_jobs.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("merged_jobs.parquet")
```

## Schema Preview (`merged_jobs.parquet`)

| Column | Parquet Type |
| --- | --- |
| `link` | `VARCHAR` |
| `title` | `VARCHAR` |
| `company` | `VARCHAR` |
| `location` | `VARCHAR` |
| `date` | `VARCHAR` |
| `time` | `VARCHAR` |
| `scrape_date` | `VARCHAR` |
| `scrape_time` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Pull today's live LinkedIn & Indeed job listings and company profiles via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-lijobs-a&utm_source=github&utm_medium=dataset&utm_campaign=linkedin-indeed-ai-ml-job-postings-2025
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset ankit0017/ai-and-ml-job-postings-linkedin-and-indeed-2025 and original public platform records) and enriched with reproducible refresh tooling._
