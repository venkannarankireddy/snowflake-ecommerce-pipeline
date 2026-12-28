# Snowflake E-commerce Batch Data Ingestion Pipeline

An end-to-end, SQL-based data engineering portfolio project that ingests synthetic e-commerce CSV files into Snowflake and transforms them into validated, business-ready analytical tables using Medallion Architecture.

## Project overview

E-commerce applications generate customer, product and order data that may contain duplicates, missing identifiers, malformed values and invalid relationships. This pipeline demonstrates how a data engineer can preserve source records, validate and standardize data, isolate rejected records, and publish consistent sales and customer metrics.

The implementation uses manual batch execution in Snowsight. It is designed as an educational, single-batch project rather than a fully automated production deployment.

## Technology stack

- Snowflake and Snowflake SQL
- Snowsight
- Named internal stages, CSV file formats and `COPY INTO`
- Medallion Architecture (Bronze, Silver, Gold)
- Role-based access control (RBAC)
- Visual Studio Code and GitHub

## Architecture

```mermaid
flowchart TD
    A[Customers CSV] --> S[Named internal stage]
    B[Products CSV] --> S
    C[Orders CSV] --> S
    F[Reusable CSV file format] -.-> S
    S -->|COPY INTO| R[Bronze: raw tables with ingestion metadata]
    R --> V[Normalize, validate and deduplicate]
    V --> M[Silver: customers and products]
    M --> O[Silver: orders and reference checks]
    V --> Q[Audit: rejected records]
    O --> Q
    R --> L[Audit: load reconciliation]
    M --> G[Gold: analytical tables]
    O --> G
    G --> H[Read-only analyst access]
```

### Layers and Snowflake objects

| Layer | Objects | Responsibility |
|---|---|---|
| Bronze | `CUSTOMERS_RAW`, `PRODUCTS_RAW`, `ORDERS_RAW` | Preserve raw fields as text and capture ingestion metadata |
| Ingestion | `BRONZE.ECOMMERCE_STAGE`, `BRONZE.CSV_FILE_FORMAT` | Store and interpret source CSV files |
| Silver | `CUSTOMERS`, `PRODUCTS`, `ORDERS` | Typed, standardized data with valid business keys and relationships |
| Gold | `DAILY_SALES`, `REVENUE_SUMMARY`, `PRODUCT_PERFORMANCE`, `CUSTOMER_ANALYTICS` | Reusable analytical reports and KPIs |
| Audit | `LOAD_AUDIT`, `REJECTED_RECORDS` | Load counts, reconciliation, duplicate and business-rule rejection details |

Project database: `ECOMMERCE_DB`. Project warehouse: `ECOMMERCE_WH` (standard, X-Small, auto-resume enabled, 60-second auto-suspend).

## Data model

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    PRODUCTS ||--o{ ORDERS : contains
    CUSTOMERS {
        string CUSTOMER_ID PK
        string CUSTOMER_NAME
        string EMAIL
        string CITY
        date REGISTRATION_DATE
    }
    PRODUCTS {
        string PRODUCT_ID PK
        string PRODUCT_NAME
        string CATEGORY
        decimal PRICE
        int STOCK_QUANTITY
    }
    ORDERS {
        string ORDER_ID PK
        string CUSTOMER_ID FK
        string PRODUCT_ID FK
        date ORDER_DATE
        int QUANTITY
        decimal UNIT_PRICE
        string ORDER_STATUS
    }
```

One order represents a purchase of one product type. `UNIT_PRICE` is the transaction-time price, not the current product catalog price. Business-key uniqueness and referential integrity are enforced by transformation logic, not merely by declaring constraints on standard Snowflake tables.

## Repository structure

```text
snowflake-ecommerce-pipeline/
├── data/
│   ├── customers.csv
│   ├── products.csv
│   ├── orders.csv
├── test_data/
│   ├── copy_error_test.csv
│   ├── copy_error_recovery.csv
│   └── idempotency_test.csv
├── sql/
│   ├── 01_environment_setup.sql
│   ├── 02_file_formats_and_stages.sql
│   ├── 03_batch_ingestion.sql
│   ├── 04_data_validation.sql
│   ├── 05_silver_transformations.sql
│   ├── 06_gold_analytics.sql
│   ├── 07_error_handling.sql
│   └── 08_performance_optimization.sql
├── screenshots/
├── .gitignore
└── README.md
```

The `data/lab/` files are used only for isolated failure and recovery experiments. Do not upload them into the project ingestion stage.

## Execution instructions

### Prerequisites

- Access to a Snowflake account and Snowsight.
- Permission to create roles, a database, schemas and a virtual warehouse, or assistance from an authorized administrator.
- The three synthetic CSV files in this repository.

### Main pipeline

Run the SQL scripts in order, reviewing each statement's output before proceeding. These are interactive learning scripts, not unattended deployment jobs. In particular, execute intentional failure tests separately and do not blindly run all statements in a file.

| Order | Script | Action |
|---|---|---|
| 1 | `01_environment_setup.sql` | Create roles, warehouse, database, schemas and grants. Replace the username placeholder with your authorized Snowflake user. |
| 2 | `02_file_formats_and_stages.sql` | Configure the reusable CSV format and internal stage. The external stage example is conceptual; do not execute it without real cloud storage and authorization. |
| 3 | `03_batch_ingestion.sql` | Upload `customers.csv`, `products.csv` and `orders.csv` through Snowsight into `ECOMMERCE_DB.BRONZE.ECOMMERCE_STAGE`, then inspect and load them. |
| 4 | `04_data_validation.sql` | Profile data quality, inspect copy history and reconcile load counts in `AUDIT.LOAD_AUDIT`. |
| 5 | `05_silver_transformations.sql` | Classify, deduplicate and load customers, then products, then orders. Verify reconciliation and commit only successful batch-scoped transactions. |
| 6 | `06_gold_analytics.sql` | Refresh daily sales, revenue summary, product performance and customer analytics. Verify metrics and test analyst permissions. |

Use the `ECOMMERCE_ENGINEER_ROLE` for routine pipeline work. Keep temporary classification tables and their dependent statements in the same session. Do not execute `ROLLBACK` after a successful `COMMIT`; use rollback instead of commit if a transaction fails.

### Optional isolated learning labs

- `07_error_handling.sql`: upload the separate lab files into `BRONZE.ERROR_LAB_STAGE`. Demonstrate `VALIDATION_MODE`, `ON_ERROR`, `VALIDATE`, COPY history, duplicate file loads, deduplication, `MERGE` and selective recovery. Replace any COPY query ID placeholders with actual query IDs. Intentional failures and `FORCE = TRUE` are confined to lab tables; do not run them against the main pipeline. Execute count-sensitive experiments in sequence against fresh or correctly prepared lab tables.
- `08_performance_optimization.sql`: compare Silver and Gold query execution, generate a temporary synthetic dataset with one million rows, test pruning and caching, inspect Query Profile, and review warehouse credit consumption. Account-level monitoring requires a suitably privileged role. Use the session-compatible Query History columns (partition metrics are inspected in Query Profile or Account Usage). Restore session settings and remove the temporary lab table when finished.

## Data quality rules

- Require business identifiers for all entities and names for customers.
- Allow optional customer email addresses, but validate their format when supplied.
- Safely convert dates and numeric fields using `TRY_TO_*` functions.
- Require positive prices and quantities, and non-negative whole-number stock quantities.
- Standardize text and order status values.
- Validate Orders against clean Silver Customers and Products.
- Retain one valid record per business key using `ROW_NUMBER()`.
- Preserve excluded raw records, source metadata and rejection reasons in the Audit layer.

## Dataset reconciliation

Expected results for the initial synthetic batch (`BATCH_001`):

| Dataset | Bronze | Valid Silver | Invalid | Excess duplicates |
|---|---:|---:|---:|---:|
| Customers | 12 | 8 | 3 | 1 |
| Products | 12 | 8 | 3 | 1 |
| Orders | 21 | 12 | 8 | 1 |
| **Total** | **45** | **28** | **14** | **3** |

The expected reconciliation is 45 source rows = 28 valid Silver rows + 17 excluded rows. The initial teaching dataset intentionally includes a high proportion of invalid and duplicate records. Compare these baselines with the actual SQL outputs before reporting them as measured project results.

## Business analytics

The Gold layer defines revenue as completed-order sales value, calculated using transaction quantity multiplied by historical transaction unit price. Pending and cancelled orders remain in Silver but do not contribute to revenue or units sold.

| KPI | Expected sample result |
|---|---:|
| Total valid orders | 12 |
| Completed orders | 9 |
| Pending orders | 2 |
| Cancelled orders | 1 |
| Units sold | 29 |
| Completed-order revenue | INR 10,206.00 |
| Average completed-order value | INR 1,134.00 |
| Completion rate | 75.00% |
| Cancellation rate | 8.33% |

The Gold tables expose daily sales, overall KPIs, product rankings and revenue contribution, and customer purchase frequency, spending, and segmentation. Revenue is reconciled across Silver orders and each Gold aggregation.

## Error handling and idempotency

- Capture ingestion history with `COPY_HISTORY` and SQL failures with `QUERY_HISTORY`.
- Preserve technical loading errors in a separate lab audit table using `VALIDATE` for supported direct COPY statements.
- Use `FORCE = FALSE` for ordinary file loads and retain original stage files for traceability.
- Refresh Silver and business rejection results for the same batch transactionally.
- Use `INSERT OVERWRITE` for full Gold refreshes.
- Demonstrate a deduplicated `MERGE` in isolated labs to recover missing records without reinserting successfully loaded business keys.

File-based load deduplication is not permanent business-key deduplication. Multi-batch production processing needs additional version tracking, concurrency controls and consistent cross-batch merge logic.

## Security and governance

| Role | Responsibility |
|---|---|
| `ECOMMERCE_ENGINEER_ROLE` | Build, load, validate and transform all project layers |
| `ECOMMERCE_ANALYST_ROLE` | Read Gold tables using existing and future SELECT grants |
| Administrative roles | Provision infrastructure, manage grants and inspect authorized account usage |

Analyst access tests include successful Gold reads and intentional denials of access to Bronze, Silver and Audit. Secondary roles are disabled during these tests. Customer analytics omits names and email addresses because these fields are not required for the chosen reports.

## Performance and cost optimization

The project uses an X-Small warehouse, auto-suspend, aggregate reuse, selective predicates, required-column projection, query tagging, Query Profile inspection, and caching experiments. Warehouse usage is monitored through Account Usage.

The one-million-row temporary dataset is a separate synthetic performance lab; the actual ingestion pipeline uses the three CSV files containing 45 source rows. Performance gains depend on the measured workload. Complete the table below using your own observed results; do not substitute invented timings or credits.

| Experiment | Baseline | Comparison |
|---|---|---|
| Silver vs Gold revenue | Add elapsed time and bytes scanned | Add elapsed time and bytes scanned |
| Partition pruning | Add partitions scanned/total | Add partitions scanned/total |
| Result reuse | Add first-run timing | Add repeat timing and reuse status |
| Warehouse cache | Add cache percentage | Add repeat cache percentage |
| Credit usage | Add project warehouse compute credits and measurement period | — |

## Screenshots and verification evidence

Add sanitized screenshots under `screenshots/` showing the stage file list, COPY load results, data reconciliation, rejected records, Gold KPIs, analyst access tests, Query Profile comparisons, and warehouse usage. Link only files actually added to the repository. Crop account identifiers, email addresses, query text containing secrets, and billing/account details that should remain private.

## Limitations and future improvements

- The pipeline is manually executed in Snowsight and currently demonstrates one logical batch.
- External cloud stages, orchestration and scheduled incremental pipelines are future extensions, not implemented features.
- Production designs should add batch-specific immutable paths, automated data quality gates, multi-batch upserts, alerting, tests, and retry orchestration.
- The simplified data model uses one product type per order; a multi-item commerce model would normally separate orders and order lines.
- Revenue represents completed-order sales value, excluding refunds, taxes, shipping and other accounting adjustments.

## References

- [Snowflake COPY INTO](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table)
- [Snowflake micro-partitions and clustering](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions)
- [Snowflake warehouse considerations](https://docs.snowflake.com/en/user-guide/warehouses-considerations)

## Author

Venkanna Rankireddy — B.Tech Artificial Intelligence and Machine Learning | Cloud Data Engineering portfolio project
