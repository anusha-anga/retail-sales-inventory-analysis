# Project walkthrough: completed work, tools, and remaining steps

## Outcome

The full-file audit and descriptive calculations are complete and reconciled from the two supplied CSV files. The inventory CSV was imported into Power BI Desktop, but the sales CSV, measures, visuals, and saved PBIX were not completed. MySQL schema and table creation succeeded in a local `retail_performance` database, but CSV loading was blocked by disabled `LOCAL INFILE` support. That setting was left unchanged. Do not describe the dashboard or SQL pipeline as finished.

## Steps, tools, reasons, and status

| Step | Work | Tool | Status |
|---|---|---|---|
| 1 | Set question around sales, returns, date-valid stock and product/store patterns | Project brief | Complete |
| 2 | Select retail dataset with related sales and inventory | Mendeley Data record | Complete |
| 3 | Verify record, files, DOI, license and stated sample | Mendeley Data | Complete |
| 4 | Preserve source and inspect CSVs read-only | PowerShell | Complete |
| 5 | Count rows/columns, inspect types, categories, blanks and dates | PowerShell | Complete |
| 6 | Validate returns, sums, arithmetic, duplicate keys and intervals | PowerShell | Complete |
| 7 | Calculate sales-to-stock interval coverage | PowerShell | Complete |
| 8 | Define metric meaning and scope limits | Audit documentation | Complete |
| 9 | Create MySQL schema and two fact-table definitions | MySQL 8 / Workbench | Complete locally |
| 10 | Import source CSVs to MySQL | Workbench `LOAD DATA LOCAL INFILE` | Blocked: local loading disabled on client/server; setting not changed |
| 11 | Run SQL validation and analysis scripts | MySQL | Pending; requires permitted CSV load |
| 12 | Import inventory CSV into Power BI | Power BI Desktop | Complete; inventory only |
| 13 | Import sales CSV and build model/measures/visuals | Power BI Desktop | Pending; no saved PBIX |
| 14 | Reconcile dashboard values to audit | Power BI and SQL | Pending |
| 15 | Write portfolio and interview explanation | Markdown documentation | Complete |

## Tools used

- **PowerShell**: read-only inspection and full-file calculation. It produced the counts, sums, interval validations, and match coverage reported in `data_quality.md`.
- **MySQL 8 / Workbench**: created a local `retail_performance` schema and sales/inventory table definitions. The client and server rejected local CSV loading because LOCAL INFILE was disabled. The setting was not enabled, and SQL analysis queries have not run against imported tables.
- **Power BI Desktop**: imported the inventory CSV into a local unsaved model. Adding the sales file and saving a finished report did not complete.
- **Mendeley Data**: dataset provenance, citation and license.
- **Excel**: used earlier to inspect the data; a large-table filtering attempt became unresponsive, so the full-file checks were done in PowerShell.
- **Codex desktop controls**: used to operate the installed applications and inspect their visible status; this is not an analytical result source.

## Findings

See `data_quality.md` for evidence and caveats. Key metrics: net sales $10,482,110.25; net units 116,995; gross profit $4,634,359.15; gross margin 44.21%; return-line share 5.96%; active inventory on 2026-04-24 is 37,187 units and $3,592,535.99 source-recorded retail value; exact one-row inventory coverage is 73.63% of sales rows.

## To finish the interactive portfolio deliverable

1. Choose an approved MySQL import path that does not require changing the disabled local loading security setting, or explicitly review the implications before changing that setting.
2. Load both tables, run `02_validation.sql`, and resolve any mismatch against the audit.
3. Run `03_analysis.sql`; compare with the documented totals.
4. Finish the Power BI model with separate sales and inventory facts, shared dimensions, signed-return measures, and an independent as-of selector.
5. Add report pages for overview, sales mix, store view, inventory snapshot, and data coverage/quality.
6. Label April 2026 partial and inventory retail value source-recorded. Do not headline recorded cost as validated or call return-line share a return rate.
7. Reconcile visuals, save a new `.pbix`, and capture screenshots only after validation.
