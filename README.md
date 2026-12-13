# Bank Operations Reporting

**An end-to-end reporting system for a Vietnamese retail bank: from daily core banking files to a Power BI dashboard.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)
![Data](https://img.shields.io/badge/Data-3.7M%20transactions-brightgreen)

> [!NOTE]
> **All data is simulated.** "Dong Lam Bank" (code `DLB`) is a made-up bank. The data is created by `python/generator` and tuned to match public numbers from the Vietnamese banking sector (see [docs/02_calibration.md](docs/02_calibration.md)). There is no real bank or customer data in this project.

---

## Overview

This project copies the real data flow of a mid-size retail bank in Vietnam:

```
Core Banking (simulated) ──EOD──▶ Extract files ──Python ETL──▶ PostgreSQL DWH ──▶ Data Mart ──▶ Power BI / Excel
                                  (pipe-delimited,      │          (stg → dwh → mart)
                                   header + trailer)    └── Data quality checks (dq)
```

Every working day, the core banking system sends end-of-day (EOD) files. Python loads them into a PostgreSQL data warehouse, checks data quality, and refreshes the reporting tables. Power BI and Excel read from these tables.

## Data Size

| Item | Value |
|---|---|
| Period | 31/12/2023 (migration) → 31/08/2026 |
| Network | 12 branches + 28 transaction offices, 61 ATMs, across **34 provinces (after the 01/07/2025 merger)** |
| Customers | 12,000 individuals + 500 SMEs |
| Account transactions | ~3.7 million |
| Credit card transactions | ~250,000 |
| Data batches | 33 monthly history batches + 21 daily EOD batches (August 2026) |

## Tech Stack

| Tool | What it does |
|---|---|
| **Python** | Simulates the core banking system, runs ETL, tests (pytest), automation |
| **PostgreSQL** | Data warehouse: staging → dimensions/facts (SCD2, partitions) → mart; stored procedures for batch loading, reconciliation, and data quality |
| **Excel** | Business plan (assumptions, branch targets, formulas), loaded into the warehouse by ETL |
| **Power BI** | Dashboards for management, deposits, lending, cards and digital channels, operations, and data quality |

## Dashboard

6 report pages, built on the `rpt` schema in PostgreSQL. Every page has Year / Region / Branch filters. Trend charts show the last 13 months.

> Dashboard labels are in Vietnamese, because the target users are Vietnamese bank managers.

| Page | Question it answers |
|---|---|
| 1. Overview | How big is the bank, how healthy are its assets, and is it on track with the plan? |
| 2. Deposits | What is the CASA / term deposit mix? Which branches hit their targets? |
| 3. Lending & Risk | Where is bad debt (NPL) by branch and product? How do loans move between debt groups? |
| 4. Customers, Cards & Channels | How many new customers? Did the card campaign work? Are customers moving to digital? |
| 5. Operations | ATM uptime, complaints, SLA, and waiting time at branches |
| 6. Data Quality | Results of 15 data quality rules after each ETL batch |

![Overview](docs/images/01_overview.png)

<details>
<summary><b>See the other 5 pages</b></summary>

![Deposits](docs/images/02_deposits.png)
![Lending & Risk](docs/images/03_lending_risk.png)
![Customers, Cards & Channels](docs/images/04_customers_cards_channels.png)
![Operations](docs/images/05_operations.png)
![Data Quality](docs/images/06_data_quality.png)

</details>

**Main techniques:** star schema with 3 dimensions and 11 facts; 80 DAX measures (end-of-period balances, YTD/YoY by cut-off date, rolling 13-month window); units built into format strings; PBIP format, so the model and report are saved as text and tracked in Git. See [docs/07_powerbi_model.md](docs/07_powerbi_model.md).

Power BI numbers match the warehouse 100% (row counts for every table and the main KPIs). Run `python -m python.etl.health_check` and check `logs/health_check.txt`.

## Business Highlights

- **Real EOD rhythm:** one file per working day. Weekend and holiday transactions are posted on the next working day. Files with a wrong trailer are rejected, and the resent `_R1` file is used.
- **Province merger on 01/07/2025:** branches and customers change province code and name. This is handled with **SCD Type 2**.
- **5-group loan classification** by days past due, combined with CIC debt groups, specific and general provisions, write-offs, and a debt group migration matrix.
- **Balances built from transactions:** opening balance + movements = closing balance for every account, reconciled with the general ledger (GL).
- **Seasons and events:** Tet (ATM withdrawals, 13th-month bonus), quarter-end deposit push, credit card campaign, rising NPL in the Can Tho cluster, ATM incidents, app errors.
- **15 data quality rules**, with errors planted in the data on purpose so the rules can find them.

## Project Structure

```
bank-operations-reporting/
├── config/              # Sample configuration
├── data/
│   ├── reference/       # Lookups: 34 provinces + 63→34 mapping, branches, products, rates, holidays
│   ├── parquet/         # Full core banking dataset, compressed as Parquet (~50 MB)
│   └── raw/             # Unpacked / generated CSV files (git-ignored)
├── docs/                # Design, calibration, data dictionary, data quality, runbook
├── excel/templates/     # Business plan 2024–2026
├── powerbi/             # Power BI dashboard (PBIP: TMDL model + PBIR report)
├── python/
│   ├── common/          # Config, file layouts
│   ├── generator/       # Core banking simulator + Excel plan builder
│   ├── tools/           # Pack / unpack Parquet data
│   └── etl/             # DB setup, batch loading, plan loading
├── sql/
│   ├── 00_setup/        # Database, schemas, batch control tables
│   ├── 01_staging/      # Staging tables
│   ├── 02_core/         # Dimensions, facts, DQ tables
│   ├── 03_mart/         # Reporting marts
│   ├── 04_procedures/   # SCD2 load, fact load, DQ, mart refresh, batch control
│   ├── 05_reports/      # Report views (rpt schema for Power BI)
│   ├── 06_exploration/  # Commented queries to explore the data
│   └── 99_tests/        # SQL tests
└── tests/               # pytest
```

## How to Run

The full dataset is already in the repo (compressed in `data/parquet`, ~50 MB). You do not need to generate it again.

```bash
pip install -r requirements.txt
copy .env.example .env                                   # add your PostgreSQL password
python -m python.tools.unpack_data                       # unpack core data -> data/raw (~15 seconds)
psql -U postgres -f sql/00_setup/00_create_database.sql
python -m python.etl.setup_db                            # create DB objects
python -m python.etl.run_pipeline --mode all             # load all 54 batches
python -m python.etl.load_plan                           # load the Excel plan
python -m python.etl.run_sql sql/05_reports/02_powerbi_views.sql   # report views for Power BI
```

Then open `powerbi/DLB_Operations_Dashboard.pbip` and click **Refresh** (details: [docs/07_powerbi_model.md](docs/07_powerbi_model.md)).

To create a different dataset (other size, other seed), run `python -m python.generator.run_generator --clean` instead of the unpack step.

Step-by-step guide and troubleshooting: [docs/05_runbook.md](docs/05_runbook.md).

## Documentation

> Detailed documents are currently in Vietnamese.

| # | Document | Content |
|---|---|---|
| 0 | [Business Context](docs/00_business_context.md) | Business background, KPI meanings, the stories in the data. **Start here.** |
| 1 | [Project Blueprint](docs/01_project_blueprint.md) | Overall design |
| 2 | [Calibration](docs/02_calibration.md) | How the numbers were tuned, and sources |
| 3 | [Data Dictionary](docs/03_data_dictionary.md) | Tables and columns |
| 4 | [Data Quality](docs/04_data_quality.md) | The 15 DQ rules |
| 5 | [Runbook](docs/05_runbook.md) | How to run and fix errors |
| 6 | [SQL Tour](docs/06_sql_tour.md) | Exploring the data with SQL (`sql/06_exploration/`) |
| 7 | [Power BI Model](docs/07_powerbi_model.md) | Data model, DAX, dashboard |

## Roadmap

- [x] Overall design and reference data
- [x] Core banking data generator (history + EOD)
- [x] PostgreSQL data warehouse, EOD batches, SCD2, marts
- [x] Python ETL, data quality checks, tests
- [x] Excel business plan → warehouse
- [x] Power BI: data model, DAX, 6-page dashboard
- [ ] Excel: daily T-1 report (Power Query) and GL reconciliation file
- [ ] Advanced analytics: NPL forecast, credit scoring, customer churn
