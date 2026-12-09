# Power BI build guide

## Load and model

1. Run `sql/01_schema_and_load.sql` in a fresh MySQL schema after confirming the file paths and local infile setting.
2. Run `sql/02_validation.sql`; compare its counts and exceptions with `docs/data_quality.md`. Resolve any difference before building visuals.
3. Connect Power BI Desktop to MySQL and import `fact_sales` and `fact_inventory`. Rename them `FactSales` and `FactInventory` if desired.
4. Create `DimProduct` from unique Product No plus description/division/category/subcategory/segment. The source audit found these attributes consistent per product.
5. Create `DimStore`, `DimSupplier`, and `DimChannel` from distinct identifiers. Use text types for IDs.
6. Create a date table for sales and relate it one-to-many to `FactSales[Transaction Date]`. Create an independent as-of date selector for interval inventory snapshots. Do not relate inventory by Start Date and assume that represents an active stock snapshot.
7. Set dimension-to-fact relationships as one-to-many and single direction. Keep the fact tables disconnected from each other.
8. Add measures from `powerbi/dax_measures.md`.

## Build pages

### 1. Overview

Cards: Net Sales, Gross Profit, Gross Margin %, Net Units, Return Line Share. Line chart by month. Add a visible note that April 2026 is partial. Add a small text note that sample findings are descriptive.

### 2. Sales mix

Bar charts for net sales by Product Category and Product Segment; stacked comparison by Sales Type. Optional supplier chart labeled “Sales attributed to supplier label.” Avoid supplier performance language.

### 3. Store view

Ranked bars for net sales and net units by Store. Since the file contains one channel only, omit a channel comparison chart.

### 4. Inventory snapshot

Add single-select as-of date. Show On Hand Units (As Of), Recorded Retail Value (As Of), zero-balance rows, negative-balance rows, and active product/store counts. Label the retail valuation as source-recorded. Do not present stock cost as a validated KPI.

### 5. Data quality and coverage

Show inventory cost mismatch count; return reason blanks; sales-to-inventory match coverage (73.63% exact interval match); and counts with existing key but no active interval (24.21%) or no key (2.16%). Use a SQL coverage result at sales-row grain and keep it separate from the fact tables.

## Final reconciliation

Before saving, compare Power BI totals against `sql/03_analysis.sql`: net sales $10,482,110.25, net units 116,995, gross profit $4,634,359.15, gross margin about 44.21%, and supplied transaction count 131,120. Confirm return sales are negative in the source and April is partial. The last-date inventory snapshot should be 37,187 units and $3,592,535.99 recorded retail value. Do not headline the $1,804,169.10 recorded cost as validated.

Save as a new `.pbix` file in your project output folder. Keep the original CSVs unchanged. Current implementation status: the inventory CSV is loaded in Power BI Desktop, but the sales CSV was not added, no measures/visuals were verified, and no `.pbix` was saved. MySQL table definitions were created in a local `retail_performance` schema, but CSV loading was blocked because LOCAL INFILE is disabled on the server/client. These steps remain pending.

