# Retail Sales & Inventory Performance Analysis

A read-only audit and descriptive analysis of a retail sales and inventory sample. The full project walkthrough, verified findings, and honest implementation status are in `docs/`.

## Dashboard

Open the [interactive dashboard](dashboard.html) for the monthly trend, top product categories and stores, and date-specific inventory snapshot. This is a standalone HTML dashboard; no saved Power BI .pbix is included yet.

![Project 6 dashboard preview](assets/dashboard_preview.png)

## Verified findings

| Measure | Result |
|---|---:|
| Net sales | $10,482,110.25 |
| Net units | 116,995 |
| Gross profit | $4,634,359.15 |
| Gross margin | 44.21% |
| Return rows | 7,491 (5.96% of rows; not a customer return rate) |
| Return value magnitude | $733,571.01 |
| Exact date-valid inventory match | 73.63% of sales rows |
| Inventory on hand, Apr. 24, 2026 | 37,187 units |
| Source-recorded retail inventory value | $3,592,535.99 |

April 2026 is partial through April 24. Inventory cost has reconciliation errors and is not presented as validated valuation. Full definitions and caveats: `docs/data_quality.md`.

## Implementation status

The file-level audit and calculations are complete. MySQL schema/table creation succeeded locally, but CSV loading was blocked by disabled `LOCAL INFILE`; no SQL analysis queries were run on imported tables. Power BI contains the imported inventory CSV only; the sales table, measures, visuals, and saved PBIX remain unfinished. See `docs/project_walkthrough.md` and `docs/interview_prep.md` for the actual tools used and interview-ready explanation.

## Data source

[Retail Transactions and Stocks Data](https://data.mendeley.com/datasets/27x8mjm8k4/1), DOI `10.17632/27x8mjm8k4.1`, CC BY 4.0. The CSVs are not included in this repository; see `data/README.md` for source and attribution. Keep originals unchanged.

## Repository contents

- `docs/`: audit, dictionary, KPI definitions, walkthrough, Power BI design, and interview prep.
- `sql/`: MySQL schema/load template, validation SQL, and analysis SQL.
- `powerbi/dax_measures.md`: measures prepared for implementation.
- `assets/`: existing dashboard preview images.
- `analysis_summary.csv`: headline output table.

The findings describe this sample only. The files contain no purchase orders, receipts, promised/actual delivery dates, customer IDs, or valid transaction IDs, so supplier delivery performance, lead time, fill rate, customer return rate, and causal stockout claims are out of scope.


