---
name: evidence-backed-answer
description: Answer public-company financial questions using EVA connector data with per-fact evidence and Ridhics deep links.
---

# EVA Evidence-Backed Answer

Use this skill when the user asks for financial statement values, trends, filing evidence, or a source-backed public-company answer.

## Workflow

1. Identify the company ticker and whether the user needs facts, a time series, full statements, or filing text.
2. Prefer EVA connector tools in this order:
   - `eva_catalog` when metric/tool choice is unclear.
   - `xbrl_facts` for multiple raw metrics or exact XBRL concepts.
   - `eva_timeseries` for one metric over time.
   - `eva_statements` for a full income statement, balance sheet, or cash flow statement.
   - `eva_filing_search` for qualitative filing passages.
   - `company_profile` for identifiers and company metadata.
3. Preserve the tool's evidence IDs in the answer. Do not invent sources.
4. State whether numeric facts are `as_filed`, `as_reported`, or another requested provenance mode.
5. Include the Ridhics deep link from the tool response when useful.

## Answer Shape

Use a compact answer:

- One-sentence conclusion.
- Small table for numeric facts.
- Evidence IDs/source note.
- Caveats from the tool warnings.
- Ridhics deep link for deeper inspection.

Never describe EVA's internal SQL or implementation. Explain the financial result, provenance mode, and source origin.
