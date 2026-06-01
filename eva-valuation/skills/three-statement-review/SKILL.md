---
name: three-statement-review
description: Review a company's income statement, balance sheet, and cash flow using EVA's source-backed statement tools.
---

# EVA Three-Statement Review

Use this skill when the user asks for a financial-statement overview, revenue/profit/cash-flow bridge, balance-sheet health, or year-over-year financial review.

## Workflow

1. Call `eva_statements` for the requested ticker and period. Use `statement="all"` unless the user names a single statement.
2. If a specific metric needs trend context, call `eva_timeseries`.
3. If the user asks "why" or "what changed," call `eva_filing_search` for MD&A or relevant filing sections.
4. Keep the response chat-sized; link to the Ridhics XBRL dashboard for full table inspection.

## Output

Produce:

- Headline financial change.
- Three short sections: income statement, balance sheet, cash flow.
- A compact table of key values with evidence IDs.
- Caveats and any missing-data warnings.
- The Ridhics deep link.

Do not create a forecast or valuation unless the user asks for it.
