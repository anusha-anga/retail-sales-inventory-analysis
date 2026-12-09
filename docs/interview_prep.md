# Interview preparation: Retail Sales & Inventory Analysis

## 60-second project pitch

“I analyzed a retail sales and inventory sample with 125,751 sales rows and 284,755 stock-validity records across 40 stores and 2,326 products. I profiled the raw files, checked return signs and arithmetic, tested inventory interval keys, and reconciled sales to the stock intervals active on each sale date. Net sales were $10.48 million, gross margin was 44.21%, and the April 24, 2026 inventory snapshot showed 37,187 units. A key finding was that only 73.63% of sales rows matched exactly one active inventory interval, so I kept sales and inventory as separate facts and made coverage a separate analysis. I also found stock cost reconciliation issues, fully blank return reasons, and no purchase-order or delivery data. That means I can describe retail patterns, but I can’t claim supplier delivery performance, a customer return rate, or causal stockouts. I prepared MySQL and Power BI implementation files; the local CSV load and saved Power BI report remain unfinished because local MySQL file loading was disabled and Power BI only has the inventory file loaded.”

Use the final sentence when asked about implementation status. Do not claim a completed PBIX or a successful MySQL CSV import.

## What the business question was

How do recorded sales, returns, product/store mix, and date-valid stock compare over time, and what should stakeholders be cautious about? This is a descriptive performance analysis. It does not establish why results occurred or predict future results.

## Dataset and provenance

- Source: Mendeley Data, *Retail Transactions and Stocks Data*, DOI `10.17632/27x8mjm8k4.1`, CC BY 4.0.
- Files: sales has 125,751 rows and 17 columns; inventory has 284,755 rows and 18 columns.
- Record description: 40 storefronts, 2,326 SKUs, three divisions. Retailer identity and full collection method are not disclosed.
- Dates span June 1, 2025 to April 24, 2026; the last month is partial.
- Sales grain: one supplied sales row. There is no valid transaction identifier, so row count is not transaction count.
- Inventory grain: one row per product/store/channel stock-validity interval, with start and end dates. It is not a daily snapshot table.

## Tools actually used

- **PowerShell**: read-only profiling of the full CSV files and computation of totals, date ranges, sign checks, interval checks, and match coverage. Source CSVs were not modified.
- **MySQL 8 and MySQL Workbench**: created the `retail_performance` schema and table definitions. CSV loading failed because `LOCAL INFILE` was disabled on both client/server policy; I left that setting unchanged. The validation and analysis SQL files are prepared but were not run on loaded tables.
- **Power BI Desktop**: imported the inventory CSV into an unsaved local model. The sales CSV was not added, and no completed report visuals or measures were verified; no PBIX was saved.
- **Mendeley Data**: verified dataset description, files, DOI, and license.
- **Excel**: available in the user's workflow, but not used for the full-file audit; earlier filtering of a large file became unresponsive.

If asked about automation or coding, explain that PowerShell was used to check the supplied data and that SQL/DAX scripts are prepared as reproducible implementation materials. Do not imply that MySQL queries or DAX measures produced the reported totals.

## Verified results to remember

| Finding | Result | Correct interpretation |
|---|---:|---|
| Positive sales | $11,215,681.26 | Sales on non-return rows |
| Return sales (signed) | −$733,571.01 | Negative source sales on return rows |
| Net sales | $10,482,110.25 | Positive sales plus signed returns |
| Net COGS | $5,847,751.10 | Signed source COGS summed |
| Gross profit | $4,634,359.15 | Net sales minus net COGS |
| Gross margin | 44.21% | Gross profit / net sales |
| Net units | 116,995 | Signed quantity, so returns reduce units |
| Return rows | 7,491 / 125,751 = 5.96% | Return-line share, not customer return rate |
| Return value magnitude | $733,571.01 | 6.54% of positive sales; descriptive ratio only |
| Supplied transaction count | 131,120 | Sum of source field; not count of rows or distinct IDs |
| Exact active inventory match | 92,591 / 125,751 = 73.63% | One date-valid product/store/channel inventory row |
| Existing key, no active interval | 30,443 / 125,751 = 24.21% | Key exists but no interval covers transaction date |
| No inventory key | 2,717 / 125,751 = 2.16% | No product/store/channel key found |
| Multiple active intervals | 0 | No ambiguous matches found |
| Snapshot on Apr. 24, 2026 | 37,187 units; $3,592,535.99 retail value | Uses rows where start <= as-of date <= end date |
| Inventory cost mismatches | 8,402 of 284,755 | Recorded cost differs from qty × unit cost by > $0.011 |

Two highest net-sales product categories were Scholar Footwear Retro Legend ($1,920,958.56) and Scholar Footwear Trailblazer ($1,909,759.99). Their combined share was about 36.54%. The two highest months were December 2025 ($1.79M) and August 2025 ($1.54M). April is partial through the 24th.

## Method: explain it step by step

1. **Protect and inspect the sources.** Read both CSVs without editing them; inspect columns, row counts, date ranges, blanks, distinct product/store/supplier counts, and data types.
2. **Check sales arithmetic and flags.** Verify returns use negative quantity, sales, and COGS; verify non-return rows are nonnegative; sum positive sales, return sales, net sales, COGS, and units.
3. **Check inventory intervals.** Check composite-key uniqueness and overlapping intervals; test recorded selling value against quantity × unit selling price; separately test stock cost arithmetic.
4. **Use a date-aware match.** For each sale, match product, store, and channel with inventory where `Start Date <= Transaction Date <= End Date`. Keep zero/multiple match counts visible. Do not inner-join and discard unmatched sales.
5. **Define metrics precisely.** Gross profit = net sales − net COGS. Gross margin = gross profit / net sales. Return-line share = return rows / all rows. Inventory snapshot uses valid intervals on a single as-of date.
6. **Communicate limitations.** Treat the results as descriptive of this sample. Highlight unmatched coverage, blank return reason, unreliable stock cost, no transaction ID, and partial April.
7. **Prepare a reproducible implementation.** Draft SQL for table creation, validation, and aggregations; prepare a star-schema approach and DAX examples. Report current execution blockers honestly.

## Model and design decisions

- Keep `FactSales` and `FactInventory` separate because one sales row may map to a stock interval based on time, and joining facts naïvely can duplicate or drop sales.
- Use shared dimensions such as product and store, with one-to-many relationships to facts. Use a date table for sales and an independent single-select as-of date for inventory intervals.
- Inventory is interval-valid: filter on both `Start Date <= selected date` and `End Date >= selected date`. Relating a calendar only to Start Date does not create a correct snapshot.
- Keep product/store/channel match coverage as a separate sales-row-level result.
- Treat supplier as an anonymized descriptive sales label. No purchase orders, receipts, lead times, promised/actual dates, or supplier score fields exist.

## Likely interview questions and concise answers

**Why did you choose this dataset?**  
It has both sales and inventory with shared product, store, and channel identifiers, enabling a useful date-aware coverage analysis. Its limits are documented, including no order or delivery data.

**How do you know returns are handled correctly?**  
I checked the `Is Return` flag against quantity, sales, and COGS signs. All 7,491 return rows were negative in those fields, and no non-return row had negative values. I therefore summed signed values to calculate net metrics.

**Why is 5.96% not a return rate?**  
It is return rows divided by all sales rows. There is no transaction ID or customer denominator, and the number of transactions field is aggregated, so it cannot estimate the share of customer orders returned.

**Why not join inventory and sales directly?**  
Inventory rows are date-valid intervals and a sale needs exactly one interval active on its date. An ordinary join risks duplicating sales or losing unmatched rows. I separately classified exact, missing-date, missing-key, and multiple matches; 73.63% had exactly one match.

**What does the 73.63% coverage tell you?**  
It means the supplied files provide one active inventory interval for about three quarters of sales rows at product/store/channel/date grain. It is a data coverage result, not proof of stock availability or a stockout rate.

**Can you say which supplier performs best?**  
No. I can rank sales attributed to supplier labels, but the data lacks purchase orders, receipts, promised and actual delivery dates, fill quantities, and other operational evidence required for supplier performance.

**Why not trust recorded inventory cost?**  
8,402 rows fail the arithmetic check against quantity × unit cost by more than $0.011, including all zero-on-hand rows with mismatches. I would reconcile source definitions and correction rules before publishing inventory cost valuation.

**How did you calculate gross margin?**  
I summed signed sales and COGS. Gross profit is net sales minus net COGS; gross margin is gross profit divided by net sales. That yields $4,634,359.15 and 44.21%.

**What would you do next?**  
Resolve the database import workflow, load sales and inventory into separate tables, run the SQL checks and reconcile every total, then finish a Power BI model with explicit measures and an as-of date selector. I would also request transaction IDs, customers (if appropriate), purchase orders, receipts, lead times, and delivery outcomes before expanding to returns or supplier operations.

**What was the biggest challenge?**  
The main analytic challenge was treating inventory as date-valid intervals instead of assuming each row was a daily snapshot. The implementation challenge was that MySQL local file loading was disabled, so I preserved the security setting and documented the incomplete import instead of claiming a successful pipeline.

**What would you change with more time?**  
I would complete the permitted SQL load, compare SQL results to the file audit, add only reconciled DAX measures, create a report with partial-period labeling and clear data-quality annotations, and have a reviewer independently validate the model.

## Responsible interview wording

Describe what you personally did accurately. If asked about ownership, say you prepared and reviewed the project with assistance, and distinguish the completed file-level analysis from the SQL/Power BI work that remains. Do not claim that you personally executed steps that were not actually completed. Use this project to explain your reasoning, the checks, the tradeoffs, and how you would finish the implementation.
