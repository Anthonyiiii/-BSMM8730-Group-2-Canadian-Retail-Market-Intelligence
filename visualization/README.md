
# Canadian Retail Market Intelligence — Power BI Dashboard

## Overview

The interactive Power BI dashboard provides insights into the Canadian retail market through three analytical report pages. It connects to the normalized MySQL database, integrating structured retail sales data, semi-structured economic indicators, and unstructured article keyword analysis.

## Power BI Application

[Download the Power BI Report (.pbix)](Canadian_Retail_Market_Intelligence.pbix)

The report includes:

- Direct connectivity to MySQL using Import mode.
- Nine normalized database tables and a dedicated retail calendar.
- DAX measures and dynamic KPIs.
- Interactive slicers and synchronized date filters.
- Integrated page navigation.
- Consistent visual design across three analytical pages.

## Dashboard Pages

### 1. Retail Sales Overview

Analyzes Canadian retail sales, historical trends, year-over-year growth, annual performance, and provincial and territorial comparisons.

![Retail Sales Overview](dashboard-screenshots/01_Retail_Sales.png)

### 2. E-commerce Performance

Examines national e-commerce sales, historical growth, annual performance, and e-commerce's contribution to total retail sales.

![E-commerce Performance](dashboard-screenshots/02_Ecommerce_Performance.png)

### 3. Economic & Competitive Landscape

Presents economic indicator snapshots, article publication trends, keyword mentions, and normalized keyword frequencies.

![Economic and Competitive Landscape](dashboard-screenshots/03_Economic_Competition.png)

## Technical Architecture

Cleaned datasets → Python data importer → MySQL normalized database → Power BI semantic model → Interactive dashboard

## Data Coverage and Limitations

- Retail and e-commerce data cover January 2017 to June 2026.
- Retail sales figures are seasonally adjusted.
- E-commerce observations are available at the national level.
- Annual figures for 2026 represent a partial year.
- Economic indicators represent selected reporting-period snapshots rather than continuous historical time series.
- Keyword frequencies describe the collected articles and do not directly measure market competition intensity.

## Running the Dashboard

1. Download the PBIX file.
2. Open it using Microsoft Power BI Desktop.
3. Explore the report using the interactive slicers and navigation buttons.
4. To refresh the source data, rebuild the MySQL database following the repository's main README instructions and configure the appropriate connection credentials.

The imported data allows users to explore the saved report without an active MySQL connection. Refreshing the data requires access to the configured database.

