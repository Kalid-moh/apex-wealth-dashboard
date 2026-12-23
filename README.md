# Apex Wealth Advisors — Performance Dashboard

An interactive Power BI report for analyzing investment transaction activity, transaction amounts, fee rates, advisor performance, asset classes, and time-based trends.

## Data privacy

The supplied source data includes client names, dates of birth, advisor names and transaction-level financial information. The provenance of the data has not been verified. Only publish the PBIX, source CSVs or report screenshots if the dataset is synthetic or you have explicit permission to share it. Otherwise, replace sensitive data with synthetic or appropriately anonymized data, refresh the PBIX, and check that no sensitive values remain in the model, visuals or metadata before publishing. Do not publish the original files as-is if they contain real confidential information.

## Dashboard preview

![Apex Wealth Advisors performance dashboard](screenshots/dashboard.webp)

The supplied screenshot displays:

| KPI | Value |
| --- | ---: |
| Total Transactions | 200 |
| Total Amount | $20,881,844.60 (shown as $20.9M on the KPI card) |
| Fee Rate | 0.96% |

The asset-class allocation in the displayed report is ETF 29.89%, Mutual Fund 24.49%, Equity 24.32%, and Bond 21.3%. ETF has the largest share of total transaction amount in this view. The 200 transactions shown in the report differ from the 208 raw CSV rows; the exact reason depends on the report's transformation and measure logic, which has not been independently verified.

## Business objective

Provide a concise performance overview that helps users explore transaction volume, monetary activity, fees and advisor performance across asset classes and branches.

## Tools

- Microsoft Power BI Desktop
- CSV source files
- Data modeling and measures
- Time-based analytics and interactive visualizations

## Source data

The following counts describe the raw CSV files, not the report's filtered or cleaned measures.

| Source | Rows | Purpose |
| --- | ---: | --- |
| clients.csv | 60 | Client attributes, segments and risk classifications |
| advisors.csv | 8 | Advisor branch and experience information |
| products.csv | 12 | Product, asset class, risk and fee information |
| transactions.csv | 208 | Transaction dates, types, quantity, price, fees, amount and status |

The transaction file includes client, advisor and product identifiers that can be used to link those dimensions. The report definition also references a DateTable and a dedicated measures table.

## Dashboard features

- KPI cards for Total Transactions, Total Amount and Fee Rate %.
- Asset Class and Branch slicers.
- Donut chart showing Total Amount by Asset Class.
- Line chart comparing Amount YTD and Amount Last Year.
- Bar chart showing Total Transactions by Advisor.
- Advisor Performance table with transaction counts, amount and fee rate.

## Data quality observations

Inspection of the supplied raw files found 208 transaction rows, 202 distinct transaction-ID values including a blank value, missing identifiers, and inconsistent capitalization of transaction types and statuses. Client, advisor and product source IDs are unique within their respective tables. Before using the results for a business decision, confirm how duplicates, blanks and inconsistent categories are treated in Power Query and the model. These are source-file observations; they are not claims about the dashboard's final filtered totals.

## Repository structure

    .
    ├── Apex Wealth Advisors — Performance Dashboard.pbix
    ├── README.md
    ├── PORTFOLIO-SNIPPET.txt
    ├── data/
    │   ├── advisors.csv
    │   ├── clients.csv
    │   ├── products.csv
    │   └── transactions.csv
    └── screenshots/
        └── dashboard.webp

## View the report locally

1. Download or clone the repository after confirming the data can be shared.
2. Open the PBIX in a compatible version of Power BI Desktop.
3. If the original CSV paths are inaccessible, open Transform data, inspect the source step for each query, and point it to the corresponding file in the data folder.
4. Apply changes and refresh.
5. Explore asset class and branch filters.

The PBIX report metadata was inspected, but the report was not run in Power BI Desktop and the actual Power Query and DAX implementations were not verified. Refresh may require adjusting source paths.

## Screenshot and verification

The screenshot was supplied by the project author and has been included unchanged. It contains advisor names and associated performance figures: review its privacy suitability before publishing, just as you would review the CSV and PBIX files. The report itself has not been run or refreshed in Power BI Desktop during packaging.

## Author

Kalid Mohammed
