# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Academic data engineering project implementing a Medallion Architecture pipeline for a heavy machinery marketplace (Marketplace de Máquinas Pesadas). The stack is Apache Spark + Delta Lake + MinIO + SQL Server, orchestrated through Jupyter notebooks.

## Setup

```bash
# Copy and configure environment
cp .env.example .env

# Start infrastructure
docker-compose up -d

# Install Python dependencies (Python 3.11, managed by UV)
uv sync

# Register Jupyter kernel
uv run python -m ipykernel install --user --name spark-delta-minio --display-name "Python (Spark Delta MinIO)"

# Start JupyterLab
uv run jupyter lab --allow-root
```

Services after `docker-compose up -d`:
- SQL Server 2022: `localhost:1433`
- MinIO API: `localhost:9020` | Console: `localhost:9001`
- JupyterLab: `localhost:8888`

## Documentation

```bash
uv run mkdocs serve   # serves at http://localhost:8000
```

## Architecture

**Data flow (Medallion Architecture):**

```
SQL Server (MarketplaceDB)
    ↓  pyodbc
Landing Zone (MinIO: s3a://landing-zone/{table}/)  ← CSV
    ↓  Spark
Bronze (MinIO: s3a://bronze/{table}/)              ← Delta Lake (Parquet + _delta_log)
```

**Notebooks — run in order:**

| Notebook | Purpose |
|----------|---------|
| `00_setup_sqlserver.ipynb` | Create MarketplaceDB schema and seed data from `data/*.csv` |
| `01_sqlserver_to_minio.ipynb` | Extract SQL Server tables → landing zone as CSV via Spark + boto3 |
| `02_csv_to_delta.ipynb` | Convert landing zone CSVs → Delta Lake tables in bronze bucket |
| `03_dml_delta.ipynb` | Demonstrate ACID operations and time-travel on Delta tables |

**Database schema** (11 tables): `tipo_maquina`, `marca`, `modelo`, `estado`, `municipio`, `vendedor`, `comprador`, `maquina`, `anuncio`, `proposta`, `transacao`.

## Key Technical Details

- **Spark runs in local[*] mode** (single-machine, no cluster). Spark UI at `http://localhost:4040` during execution.
- **MinIO requires `spark.hadoop.fs.s3a.path.style.access = true`** — virtual-host-style S3 addressing (the AWS default) fails with MinIO; path-style must be explicit.
- **Delta Lake integration** requires `delta-spark==3.2.0` matching `pyspark==3.5.3`; version mismatches silently break the catalog.
- **SparkSession must include Delta extensions** (`delta.sql.extensions` + `DeltaSparkSessionExtension`) for DML and time-travel to work.
- **pyodbc** is used directly (not Spark JDBC) to read SQL Server — results flow through pandas before becoming Spark DataFrames.
- **`DeltaLog.clearCache()`** is called at the start of notebooks 02 and 03 to prevent stale Delta metadata when rerunning cells.
- `data/` directory contains the 11 seed CSV files loaded in notebook 00.
- No automated tests exist — all validation is manual via notebook cell output.
