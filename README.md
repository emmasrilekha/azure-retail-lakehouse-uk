# Azure UK Retail Sales Lakehouse

> End-to-end Azure Data Lakehouse built on UK ONS retail sales data.
> Medallion architecture (Bronze → Silver → Gold) with metadata-driven ADF pipelines,
> Databricks PySpark, Delta Lake, Unity Catalog, and Azure DevOps CI/CD.

---

## Architecture




---

## Tech Stack

| Service | Purpose | Version |
|---|---|---|
| Azure Data Factory | Metadata-driven ingestion pipelines | V2 |
| ADLS Gen2 | Bronze / Silver / Gold storage | - |
| Azure SQL | Source system + config/log tables | - |
| Databricks | PySpark transformation notebooks | Runtime 16.4 LTS |
| Delta Lake | ACID storage format, SCD Type 2 MERGE | 3.x |
| Unity Catalog | Data governance and lineage | - |
| dbt | Gold layer SQL models and tests | 1.8.0 |
| Azure DevOps | CI/CD pipeline to deploy notebooks | - |
| Azure Key Vault | Secret management | - |

---

## Project Structure

```
azure-retail-lakehouse-uk/
├── adf/                    # ADF ARM template exports
├── databricks/             # PySpark transformation notebooks
├── sql/                    # Source table DDL and config setup
├── dbt/                    # dbt Gold layer models and tests
├── devops/                 # Azure DevOps YAML pipeline
├── docs/                   # Architecture diagram and data dictionary
└── README.md
```

---

## Pipeline Architecture

**Source:** ONS UK Retail Sales Index (public government data)
**Ingestion:** ADF metadata-driven pipeline reads from `pipeline_config` table,
uses watermark-based incremental strategy to land CSV files in Bronze container.

**Bronze:** Raw files ingested as-is with audit columns (ingestion_timestamp, source_system).

**Silver:** PySpark cleansing — null removal, type casting, ROW_NUMBER deduplication,
string standardisation. Written to Delta format with OPTIMIZE + ZORDER.

**Gold:** Star schema — FactRetailSales, DimProduct (SCD Type 2 via Delta MERGE),
DimRegion, DimDate. Registered in Unity Catalog for governance and lineage.

---

## Key Design Decisions

**Why watermark incremental over full load?**
ONS data grows monthly. Full reload at scale wastes compute and time.
Watermark compares `last_modified` timestamp to only pull new/changed rows.

**Why Delta Lake MERGE for SCD Type 2?**
Delta's MERGE statement handles matched/unmatched rows atomically.
It sets `is_current = false` on changed records and inserts the new version — no manual deletes.

**Why Unity Catalog?**
Provides 3-level namespace (catalog.schema.table), table-level access control,
and automatic data lineage — essential in enterprise environments.

---

## Screenshots







---

## Data Source

UK Office for National Statistics — Retail Sales Index
Public dataset, free to use: https://www.ons.gov.uk/businessindustryandtrade/retailindustry

---

## Author

Srilekha Emma | Azure Data Engineer
GitHub: https://github.com/srilekhaemma
