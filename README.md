# Task 02 - Analyze Sales and Margins 

Data Analyst Internship (Swynex) Task-2
Only Microsoft Excel use

## Files
| File | What it is |
|---|---|
| `Task02_Sales_Margin_Analysis.xlsx` | Analysis workbook (main deliverable) |
| `findings.md` | Short written findings |
| `validation_results.csv` | 8 test cases in the template columns |
| `clean_transactions.csv` | Input from Task 01 (483 clean rows) |
| `retail-sales-raw.csv` | Original raw input (unchanged) |
| `data-dictionary.csv` | Field descriptions |

Workbook sheets: README, Analysis, Summary, Month_x_Category, Findings, Reconciliation, Clean_Data, Test_Data, Validation.

## Steps (original -> output)
1. `retail-sales-raw.csv` (525 rows) was cleaned in Task 01 -> `clean_transactions.csv` (483 rows). That file is the input here (`Clean_Data` sheet).
2. Calculation columns added: month, valid_row, net_sales (quantity x unit_price), cost (quantity x unit_cost), gross_profit.
   Returned rows (returned = 1) get 0 for net sales and cost.
3. `Analysis` sheet (the supplied template) uses SUMIFS / COUNTIFS to give net_sales, gross_profit, margin_pct and return_rate for every month x region x category.
4. `Summary` and `Month_x_Category` show totals by month, category and region.
5. `Reconciliation` and `Validation` check that all totals agree.

## Results
| Item | Value |
|---|---|
| Net sales | 699,180 |
| Gross profit | 244,662.88 |
| Gross margin | 35.0% |
| Return rate | 8.1% (39 of 483) |

![Sales by Month](https://github.com/mayankvishwakarmalabs/SWYNEX-Sales-margin-Analysis-Task-02/blob/main/photo_6104784025852516692_y.jpg)

![Sales by category](https://github.com/mayankvishwakarmalabs/SWYNEX-Sales-margin-Analysis-Task-02/blob/main/photo_6104784025852516691_y.jpg)


## Formulas
- Margin % = gross profit / net sales (shows N/A if net sales is 0)
- Return rate = returned valid transactions / all valid transactions (N/A if 0)

## Validation
8 tests on the `Validation` sheet (and `validation_results.csv`). T01-T03 use small synthetic rows (normal, empty/returned-only group, quantity -2 rule break). T04-T08 check the real data. The Pass/Fail cells are formulas.

## Assumptions
- Task 01 clean rows are the input; returned rows are excluded from net sales and cost but counted in the return rate.
- Return rate uses transaction counts, not money.
- Extra safety rule: quantity >= 1, unit_price > 0, unit_cost >= 0 (no real row broke it).
- The numbers 525, 25, 17 and 699,180 on the Reconciliation sheet are typed from my Task 01 quality log (blue cells).

## Limitations
- The 17 quarantined rows from Task 01 are not included.
- Refund amounts are unknown, so returned rows are simply left out.
- Only 5 months of data; no price or discount data, so findings show what, not why.
- Tested only in Excel (recalculated with LibreOffice too).
