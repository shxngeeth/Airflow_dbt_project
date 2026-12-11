# Retail Data Platform: Airflow + dbt + Databricks

A hypothetical retail data platform built on **synthetic data**. It moves data from a PostgreSQL source into a Databricks lakehouse (bronze, silver, gold), transforms it with dbt, and orchestrates the whole chain with Apache Airflow running in Docker.

The project focuses on two questions: is the platform **secure**, and can its data be **trusted**? Security controls and automated quality checks are applied at every layer, not only at the end.

> This is a learning and portfolio project. It is not linked to any real company, and all data is synthetic. The pipeline structure follows a public online learning project; the security and quality evaluation (controls, tests, findings and limitations) is my own addition.

## Architecture
![Build plan](Build%20plan.png)

```
Neon PostgreSQL (synthetic source, schema "raw")
        |
        v   Databricks Lakeflow Connect (query-based capture)
   BRONZE  raw data exactly as received
        |
        v   dbt incremental models (watermark on updated_timestamp)
   SILVER  cleaned, typed tables + one big table (obt_b)
        |
        v   dbt ephemeral models + snapshots (SCD Type 2)
   GOLD    star schema: fact_orders + dimension tables

Apache Airflow 3.4 (Docker Compose) runs the chain daily as one DAG.
```

## Tech stack

| Area | Tool |
|---|---|
| Source database | Neon (serverless PostgreSQL) |
| Ingestion | Databricks Lakeflow Connect (Free Edition) |
| Transformation | dbt Core 1.12 + dbt-databricks 1.13 |
| Orchestration | Apache Airflow 3.4 in Docker Compose |
| Language | SQL (Jinja), Python 3.12 |

## What it does

- **Incremental silver models:** each run only processes rows newer than the latest `updated_timestamp` already loaded (`is_incremental()` with a `COALESCE` fallback for the first run).
- **Star schema in gold:** `fact_orders` plus dimension tables, linked with surrogate keys (`dbt_utils.generate_surrogate_key`).
- **History tracking:** dbt snapshots keep SCD Type 2 history for dimensions.
- **One big table:** `obt_b` joins the silver tables through a Jinja configuration list.
- **One DAG, ten tasks:** ingest, clean, source freshness, silver build and tests (technical, then business), then gold (ephemeral, dimensions, facts). If a test fails, later layers do not run.

The dbt project reports: 14 models, 5 data tests, 5 snapshots, 6 sources.

## Security and quality controls

| Control | How it is applied |
|---|---|
| No hard-coded secrets (OWASP A07) | Tokens are read from environment variables; `.env` and `profiles.yml` are git-ignored |
| Secret scanning | GitHub push protection; `git grep` checks before pushing |
| Least privilege (NIST CSF 2.0 Protect) | Token scopes limited to what each tool needs; scoped IAM policy designed for S3 |
| Data minimisation (UK GDPR Art. 5(1)(c)) | Synthetic data only, no real personal fields |
| Data quality (Wang and Strong, 1996) | `not_null` and `unique` tests on keys, a test on the one big table, source freshness, row-count reconciliation between layers |

## Test results

Replace this table with your own numbers from your run.

| Check | Result |
|---|---|
| `dbt test --select silver_t` | PASS=4, WARN=0, ERROR=0 |
| `dbt test --select obt_b` | PASS=1, WARN=0, ERROR=0 |
| Source freshness | _add result_ |
| Row counts (silver order items / obt_b / fact_orders) | _add counts_ |
| Airflow DAG run | all 10 tasks succeeded |

## Findings and known limitations

- **Fixed:** three silver models used `AND` instead of `WHERE` in the incremental filter; found by `dbt run` and corrected.
- **Fixed:** a Databricks token was hard-coded in two DAG files. GitHub push protection blocked the push, the token was removed and revoked, and credentials now come from environment variables.
- **Open:** the employees join in `obt_b` matches on `store_id`, so an order line can match several employees and multiply rows. Row-count reconciliation exposes this.
- **Open:** the AWS S3 role could not be validated by Databricks (assume-role step failed), so a Unity Catalog Volume is used instead. The least-privilege S3 control is designed but not proven.
- Small synthetic dataset, no load or performance testing, and tests cover structure, keys and nulls rather than business rules.

## Getting started

### Prerequisites

- Docker Desktop (with WSL 2 on Windows)
- Python 3.12 and a virtual environment
- A Neon PostgreSQL database with synthetic data
- A Databricks workspace (Free Edition is enough) with a SQL warehouse

### 1. Configure secrets (never commit these files)

Create a `.env` file next to `Docker-compose.yaml`:

```
AIRFLOW_UID=50000
DATABRICKS_HOST=https://<your-workspace>.cloud.databricks.com
DATABRICKS_TOKEN=<your-token>
```

Create `profiles.yml` for dbt (outside the repo, or git-ignored):

```yaml
walmart_project:
  target: dev
  outputs:
    dev:
      type: databricks
      host: <your-workspace-host>
      http_path: /sql/1.0/warehouses/<your-warehouse-id>
      catalog: <your-catalog>
      schema: <your-schema>
      threads: 1
      token: "{{ env_var('DATABRICKS_TOKEN') }}"
```

Use a token with the `sql` scope for dbt. Never paste a token into code, a screenshot or a chat.

### 2. Start Airflow

```
docker compose up -d
```

Open http://localhost:8081, find the `orchestrate` DAG and trigger it.

### 3. Run dbt manually (optional)

```
cd walmart_project
dbt debug
dbt test --select silver_t
dbt test --select obt_b
```

If dbt shows `KeyError ... custom_schema.sql` after renaming or copying folders, delete `target/partial_parse.msgpack` or add `--no-partial-parse`.

## Repository layout

```
dags/            Airflow DAG (orchestrate)
plugins/         Airflow plugins
walmart_project/ dbt project (models, snapshots, macros, tests)
Docker-compose.yaml
Dockerfile
requirements.txt
```

Adjust this to match your folders.

## Not in this repository

`.env`, `profiles.yml`, logs, `target/`, `dbt_packages/`, tokens and any real data are excluded by `.gitignore`.

## Future work

- Move secrets to a managed store with automated scanning (pre-commit and CI).
- Add business-rule tests and run them in continuous integration.
- Fix the employees join with a proper employee key.
- Add masking, role-based access and a retention policy for real personal data.
- Retry the S3 role and read the AWS CloudTrail log.
- Add alerting and monitoring to the DAG.

## References

- NIST (2024) *The NIST Cybersecurity Framework (CSF) 2.0*, CSWP 29. https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf
- OWASP Top 10: https://owasp.org/Top10/
- Wang, R.Y. and Strong, D.M. (1996) 'Beyond accuracy: what data quality means to data consumers', *Journal of Management Information Systems*, 12(4), pp. 5-33.
- Armbrust, M. et al. (2021) 'Lakehouse: a new generation of open platforms that unify data warehousing and advanced analytics', CIDR.

## Author

Shangeeth, BSc Computing Science, Coventry University London.
