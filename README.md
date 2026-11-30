
# Canadian Retail Market Intelligence
### BSMM 8730 - Data Acquisition and Management | Group 2
University of Windsor

## Project Overview

The Canadian Retail Market Intelligence project integrates Statistics Canada retail sales and economic indicators with Competition Bureau Canada articles to support data-driven analysis of the Canadian retail market.

The application combines structured, semi-structured, and unstructured data through an integrated data acquisition, processing, storage, and visualization architecture.

Python prepares and imports the source datasets, MySQL stores the records in a normalized relational database, SQL supports analytical queries and data validation, and Microsoft Power BI provides an interactive business intelligence dashboard.

## Interactive Power BI Application

The Power BI dashboard connects directly to the normalized MySQL database using Import mode and provides three interactive analytical report pages.

- [Download the Power BI Application (.pbix)](visualization/Canadian_Retail_Market_Intelligence.pbix)
- [Dashboard Documentation and Visual Previews](visualization/README.md)
- [Dashboard Screenshots](visualization/dashboard-screenshots/)

### 1. Retail Sales Overview

Provides insights into national retail sales, monthly trends, year-over-year growth, annual performance, and provincial and territorial comparisons.

![Retail Sales Overview](visualization/dashboard-screenshots/01_Retail_Sales.png)

### 2. E-commerce Performance

Analyzes national e-commerce sales, historical growth, annual performance, and e-commerce's contribution to total Canadian retail sales.

![E-commerce Performance](visualization/dashboard-screenshots/02_Ecommerce_Performance.png)

### 3. Economic & Competitive Landscape

Presents economic indicator snapshots, article publication trends, keyword mentions, and normalized keyword frequencies from Competition Bureau Canada articles.

![Economic and Competitive Landscape](visualization/dashboard-screenshots/03_Economic_Competition.png)

### Application Features

- Direct MySQL database connectivity.
- Nine normalized database tables.
- Dedicated retail calendar dimension.
- DAX measures and dynamic KPIs.
- Interactive filtering and cross-visual interactions.
- Synchronized retail and e-commerce date slicers.
- Independent economic indicator and article publication filters.
- Integrated page navigation.
- Consistent visual design across all three report pages.

## System Architecture

```mermaid
flowchart TD
    A[Structured Data: Retail Sales] --> D[Python Data Processing]
    B[Semi-Structured Data: Economic Indicators] --> D
    C[Unstructured Data: Competition Bureau Articles] --> D
    D --> E[Cleaned Data Snapshots]
    E --> F[Python Data Importer]
    F --> G[MySQL Normalized Database]
    G --> H[SQL Analysis and Validation]
    G --> I[Power BI Semantic Model]
    I --> J[Retail Sales Overview]
    I --> K[E-commerce Performance]
    I --> L[Economic and Competitive Landscape]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data acquisition, preparation, import and reconciliation |
| CSV | Cleaned data snapshots |
| JSON | Semi-structured economic indicator data |
| MySQL | Relational data storage and management |
| SQL | Analytical queries, validation and data retrieval |
| Power BI | Interactive visualization and business intelligence |
| DAX | Dynamic calculations, KPIs and analytical measures |
| GitHub | Version control, collaboration and application distribution |

## Project Documentation

- [User Requirements and Analysis](docs/submissions/user_requirements_and_analysis.pdf)
- [Project Documentation: Design](docs/submissions/project_design.pdf)
- [Schema, keys, data dictionary and design boundaries](docs/database_design.md)
- [Requirements-to-implementation mapping](docs/requirements_traceability.md)
- [Validation record](docs/validation.md)
- [Development support note](docs/ai_assistance.md)
- [Power BI Dashboard Documentation](visualization/README.md)

## ERD 1.0

![ERD 1.0](docs/figures/ERD_1.0.png)

The schema contains **nine base tables and seven foreign keys**, plus one derived view. The view is omitted from the ERD. Article keyword counts use a junction table; publication date is the primary key of `date_info` and a foreign key in `web_articles`.

| Base table | Current snapshot rows |
|---|---:|
| retail_sales | 69,115 |
| economic_indicators | 38 |
| web_articles | 7 |
| geography_info | 23 |
| industry_info | 30 |
| indicator_info | 5 |
| date_info | 6 |
| keyword_info | 5 |
| article_keyword_metrics | 35 |

Counts of reference and junction rows are different from source-record counts. `article_keyword_frequencies` provides 35 derived rows, including zero counts, without storing duplicate frequency columns.

## Rebuild from the Tracked CSV Snapshot

Use Python 3.9+ and MySQL 8.0.16+ (tested on MySQL 8.3). Run commands from the repository root. Existing notebooks remain the original preparation record; rebuilding the current snapshot does not require re-scraping websites.

**Use a new database. These files create the agreed schema from scratch; they do not migrate an existing Workbench database.**

Surrogate geography, industry and indicator IDs are assigned deterministically for this rebuild and need not equal IDs in an older local database. Do not copy these IDs between database instances.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

# Replace YOUR_USER with your own MySQL account.
# Passwords are prompted.

mysql -u YOUR_USER -p -e "CREATE DATABASE data_acq_project_rebuild CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"

mysql -u YOUR_USER -p data_acq_project_rebuild < sql/data_acq_project_schema.sql

python scripts/import_data.py --database data_acq_project_rebuild --user YOUR_USER

mysql -u YOUR_USER -p data_acq_project_rebuild < sql/validation.sql

python scripts/import_data.py --database data_acq_project_rebuild --user YOUR_USER --validate-only
```

On Windows, the schema and validation SQL files can also be opened and executed using MySQL Workbench. Python commands can be executed from the repository directory using the integrated terminal in Visual Studio Code.

Optional `--host`, `--port`, and `--socket` arguments select your connection. Passwords are prompted or read from `MYSQL_PASSWORD`; never commit credentials.

The import uses a single transaction, loads parents before children, preserves empty economic levels as SQL NULL, and reconciles every imported row before committing. A populated target is accepted only if it exactly matches the prepared snapshot; mismatches stop without overwriting it. To use a changed snapshot, create another rebuild database.

```bash
# Offline source validation; no database connection:
python scripts/import_data.py --database unused --check-csv

python -m unittest discover -s tests -v

# Read-only query examples:
mysql -u YOUR_USER -p data_acq_project_rebuild < sql/analysis_queries.sql
```

`sql/import_data.sql` is retained as a pointer to the Python importer. The old direct CSV-to-three-wide-tables LOAD DATA statements no longer apply. The historical SQL File 6 is an execution log, not a setup script, and is intentionally not published as the canonical schema.

## Running the Power BI Application

### Option 1: Explore the Saved Dashboard

1. Install Microsoft Power BI Desktop.
2. Download `visualization/Canadian_Retail_Market_Intelligence.pbix`.
3. Open the file in Power BI Desktop.
4. Navigate between the three report pages.
5. Use the available slicers, charts and interactive filters.

The PBIX file contains imported data, allowing users to explore the saved dashboard without an active MySQL connection.

### Option 2: Connect and Refresh the MySQL Data

1. Rebuild the MySQL database using the instructions above.
2. Ensure that the required MySQL connector for Power BI is installed.
3. Open the PBIX file in Power BI Desktop.
4. Open Power Query Editor and review the data source settings.
5. Configure the MySQL server and database name to match your local environment.
6. Authenticate using your own MySQL credentials.
7. Refresh the report.

The development instance used the database name `data_acq_project_update` on `localhost`. Users who rebuild the database as `data_acq_project_rebuild` must update the Power BI source configuration accordingly.

The Power BI application uses the nine normalized base tables and a dedicated DAX-generated retail calendar. Keyword frequencies are calculated dynamically using DAX measures.

Database credentials must not be committed to the repository.

## Sources and Analytical Limits

| Input | Tracked data | Coverage |
|---|---|---|
| [StatCan Table 20-10-0056-01](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=2010005601) | structured_data/retail_sales_clean.csv | 69,115 observations; Jan 2017-Jun 2026 |
| Statistics Canada economic-indicator JSON snapshot | semi_structured_data/ind-econ_(semi-structured data).json and economic_indicators_clean.csv | 38 selected observations, five indicator types; limited reporting periods |
| Competition Bureau Canada public articles | unstructured_data/web_articles_clean.csv | Seven articles, Oct 2022-Sep 2026; individual URLs retained in source_url |

- Filter a single industry, sales type, adjustment and geographic level before comparing totals. National, provincial and metropolitan records overlap; industry aggregates also overlap.
- The dashboard uses seasonally adjusted retail sales and the overall retail trade classification (NAICS 44-45).
- E-commerce data in this snapshot is national. Provincial e-commerce coverage is not available.
- Annual retail and e-commerce figures for 2026 represent a partial year ending in June.
- Economic levels use different units. Retain reporting period, release date, growth basis and the difference between percentages and percentage points. CPI and GDP source levels are missing; their growth values remain available.
- The economic snapshot is not a historical time series. Monthly economic periods do not overlap the available retail months; any quarterly comparison needs explicit period and measurement alignment. No automatic record-level join is implied.
- Keyword metrics describe the collected article text, not measured competition intensity or sentiment. The original scraper can repeat some webpage sections and extracts dates heuristically; this update preserves that evidence, rather than claiming it has been re-audited.
- Geographic parent relationships and finer CMA/CMA-part labels remain deferred, as agreed. `geography_level` retains the current ERD 1.0 categories.

## Repository Structure

```text
Canadian-Retail-Market-Intelligence/
├── docs/
├── scripts/
├── semi_structured_data/
├── sql/
├── structured_data/
├── tests/
├── unstructured_data/
├── visualization/
│   ├── Canadian_Retail_Market_Intelligence.pbix
│   ├── README.md
│   └── dashboard-screenshots/
│       ├── README.md
│       ├── 01_Retail_Sales.png
│       ├── 02_Ecommerce_Performance.png
│       └── 03_Economic_Competition.png
├── .gitignore
├── README.md
└── requirements.txt
```

- `structured_data/`, `semi_structured_data/`, `unstructured_data/`: original datasets and exploratory notebooks.
- `sql/`: current schema, validation and analysis queries.
- `scripts/`: repeatable snapshot import and source reconciliation.
- `tests/`: checks for missing values, duplicate business keys and metric consistency.
- `docs/`: supplied project submissions, ERD, schema reference and implementation status.
- `visualization/`: Power BI application, dashboard documentation and visual previews.

## Current Progress

| Workstream | Status |
|---|---|
| Initial acquisition and cleaning | Existing snapshot and notebooks retained |
| Requirements and design | Supplied PDFs included |
| Nine-table database and snapshot import | Implemented; isolated rebuild and reconciliation tested |
| SQL examples | Available; interpretation and final business analysis ongoing |
| Geographic hierarchy refinement | Deferred |
| Power BI database connectivity | Implemented |
| Power BI semantic model and DAX measures | Implemented |
| Retail Sales Overview | Implemented |
| E-commerce Performance | Implemented |
| Economic & Competitive Landscape | Implemented |
| Power BI application distribution | PBIX file and screenshots available |
| Final application validation | Pending final acceptance testing |
| Online application deployment | Pending publication |

## Team Members

- Quan Yuan - Data Management & Database Lead
- Jiya Kiran Khadgi - Documentation Lead
- Santiago Pinzon Niño - Data Analysis & Business Analysis Lead
