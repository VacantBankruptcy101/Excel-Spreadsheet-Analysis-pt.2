# Excel Spreadsheet Analysis Pt. 2 — Week 6 Mortgage Quiz

Portfolio showcase by **Daniel Fowler** (Davenport University, MATH120).

This repository showcases the Week 6 Quiz Excel workbook comparing 30-year and 15-year fixed-rate mortgage amortization schedules for a **$250,000 loan at 5.10% annual interest**, plus an APA 7th edition research paper documenting the key findings.

## Key findings

| Measure | 30-Year (360 payments) | 15-Year (180 payments) | Difference |
| --- | ---: | ---: | ---: |
| Monthly payment | $1,357.37 | $1,990.03 | +$632.66 |
| Total payments | $488,654.80 | $358,205.68 | −$130,449.12 |
| Total interest | $238,654.80 | $108,205.68 | −$130,449.12 |
| Principal repaid | $250,000.00 | $250,000.00 | $0.00 |
| Ending balance | $0.00 | $0.00 | $0.00 |

The 15-year loan costs $632.66 more per month but saves **$130,449.12 in interest** and builds equity roughly twice as fast. Both schedules amortize fully to a $0 balance using live Excel formulas.

## Contents

- `Week 6 Quiz_Daniel Fowler.xlsx` — the quiz workbook (cover sheet + 30-year and 15-year amortization tabs, live formulas with values displayed)
- `dataAnalyis.docx` — APA 7th edition research paper documenting the key findings
- `data/mortgage-comparison.csv` — summary comparison in CSV form
- `docs/analysis.md` — analysis notes

## Method

Monthly payment computed with the standard amortization formula; each schedule row splits the payment into interest on the prior balance and principal as the remainder. Totals are sums of the schedule rows.
