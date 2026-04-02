---
name: dax-authoring
description: "Write, debug, and optimize DAX measures for Power BI financial models. Covers time intelligence, KPIs, variance analysis, running totals, and ratio calculations. Use when: user needs a new measure or calculated column, an existing formula returns wrong results, user mentions CALCULATE / FILTER / time intelligence, or user needs percentage, growth, or YTD calculations. Not for Power Query M transformations."
---

# DAX Measure Authoring

## Critical Rules — Read Before Writing Any DAX

- **Never use calculated columns for aggregatable values** — always use measures so filter context works correctly.
- **Always use `DIVIDE(numerator, denominator, 0)`** instead of `/` — avoids divide-by-zero errors.
- **Always declare variables with `VAR`/`RETURN`** for any formula longer than one line — improves readability and performance.
- **Date table must be marked as a date table** and have a contiguous date range — required for time intelligence functions.
- **Never embed hardcoded years or periods** in measures — use `TODAY()`, `MAX('Date'[Date])`, or a parameter table instead.
- **Use `SELECTEDVALUE()`** not `VALUES()` when you expect a single scalar — `VALUES()` returns a table.
- **Avoid iterators (`SUMX`, `AVERAGEX`) over large tables** unless necessary — prefer pre-aggregated measures.

---

## Step 1: Gather Context

Before writing any formula, confirm:

| Question | Why it matters |
|---|---|
| What table does the base fact live in? | Determines the measure home table |
| What is the grain of the fact table? | Affects whether to use SUM vs SUMX |
| Is there a dedicated Date table? | Required for time intelligence |
| Should the measure respect all slicers, or ignore some filters? | Determines use of `ALL`, `ALLSELECTED`, `REMOVEFILTERS` |
| Is this a measure or a calculated column? | Determines evaluation context |

---

## Step 2: Choose the Right Pattern

### Basic Aggregation
```dax
Revenue =
SUM ( 'FactSales'[Revenue] )
```

### Safe Ratio
```dax
Gross Margin % =
DIVIDE (
    [Gross Profit],
    [Revenue],
    0
)
```

### Variance (Absolute and %)
```dax
Revenue vs Budget =
[Revenue] - [Revenue Budget]

Revenue vs Budget % =
DIVIDE (
    [Revenue vs Budget],
    [Revenue Budget],
    0
)
```

### VAR/RETURN Pattern (use for all multi-step calculations)
```dax
EBITDA Margin % =
VAR Revenue = [Revenue]
VAR EBITDA  = [EBITDA]
RETURN
    DIVIDE ( EBITDA, Revenue, 0 )
```

### CALCULATE with filter override
```dax
Revenue All Regions =
CALCULATE (
    [Revenue],
    REMOVEFILTERS ( 'DimRegion' )
)

Revenue Prior Year =
CALCULATE (
    [Revenue],
    SAMEPERIODLASTYEAR ( 'Date'[Date] )
)
```

---

## Step 3: Time Intelligence Patterns

**Prerequisite:** A date table marked as a Date Table, with a relationship to the fact table on the date key.

### Year-to-Date
```dax
Revenue YTD =
TOTALYTD (
    [Revenue],
    'Date'[Date]
)
```

### Quarter-to-Date
```dax
Revenue QTD =
TOTALQTD (
    [Revenue],
    'Date'[Date]
)
```

### Prior Period (flexible — works with any period slicer)
```dax
Revenue PY =
CALCULATE (
    [Revenue],
    SAMEPERIODLASTYEAR ( 'Date'[Date] )
)
```

### Rolling 12 Months (LTM)
```dax
Revenue LTM =
VAR LastDate = MAX ( 'Date'[Date] )
VAR StartDate = DATE ( YEAR ( LastDate ) - 1, MONTH ( LastDate ) + 1, 1 )
RETURN
    CALCULATE (
        [Revenue],
        'Date'[Date] >= StartDate,
        'Date'[Date] <= LastDate
    )
```

### YoY Growth %
```dax
Revenue YoY % =
VAR PY = [Revenue PY]
RETURN
    DIVIDE ( [Revenue] - PY, PY, BLANK () )
```

> Use `BLANK()` as the alternate result for growth rates — prevents misleading 0% when prior year is empty.

---

## Step 4: KPI Measures

For each KPI, define three measures: Actuals, Target, and Status.

```dax
-- Actuals
Revenue =
SUM ( 'FactSales'[Revenue] )

-- Target (from a budget/target fact table)
Revenue Budget =
SUM ( 'FactBudget'[Revenue] )

-- Variance
Revenue vs Budget % =
DIVIDE (
    [Revenue] - [Revenue Budget],
    [Revenue Budget],
    BLANK ()
)

-- Status flag (1 = on/above target, 0 = below)
Revenue KPI Status =
IF ( [Revenue vs Budget %] >= 0, 1, -1 )
```

Use the KPI visual in Power BI and bind Actuals → Value, Target → Target, Status → Status.

---

## Step 5: Calculated Columns (when genuinely needed)

Use calculated columns only for:
- Attributes needed for sorting or grouping that can't be derived from existing columns
- Row-level classifications (e.g. deal tier based on size)
- Joining keys not available in source

```dax
-- In DimDeal table: deal size tier
Deal Size Tier =
SWITCH (
    TRUE (),
    'DimDeal'[DealValue] >= 1000000000, "Large Cap (>$1B)",
    'DimDeal'[DealValue] >= 250000000,  "Mid Cap ($250M–$1B)",
    'DimDeal'[DealValue] >= 50000000,   "Small Cap ($50M–$250M)",
    "Sub $50M"
)
```

---

## Step 6: Debugging Checklist

If a measure returns wrong or unexpected results:

1. **Wrap in a table visual** with all relevant dimension columns — confirm grain.
2. **Check filter context** — add a `CALCULATE ( [Measure], ALL () )` version to see unfiltered total.
3. **Use `ISFILTERED()` / `ISCROSSFILTERED()`** to confirm which columns are in context.
4. **Check relationship direction** — bidirectional cross-filter can cause double-counting.
5. **Verify date table** is marked and relationship is active, not inactive.
6. **Use DAX Studio or Performance Analyzer** to identify slow sub-expressions.

---

## Common Financial Measures Reference

| Measure | Formula Pattern |
|---|---|
| Revenue Growth YoY % | `DIVIDE([Revenue] - [Revenue PY], [Revenue PY], BLANK())` |
| Gross Margin % | `DIVIDE([Gross Profit], [Revenue], 0)` |
| EBITDA Margin % | `DIVIDE([EBITDA], [Revenue], 0)` |
| Net Debt | `[Total Debt] - [Cash and Equivalents]` |
| EV / EBITDA | `DIVIDE([Enterprise Value], [EBITDA], BLANK())` |
| Cost-to-Income Ratio | `DIVIDE([Operating Costs], [Net Revenue], 0)` |
| AUM (fund total) | `SUMX ( 'FactPositions', 'FactPositions'[NAV] )` |
| Portfolio Return % | `DIVIDE([Realized + Unrealized Gain], [Cost Basis], BLANK())` |

---

## Important Notes

- Format measures immediately: right-click → Format → set decimal places and currency symbol.
- Store all measures in a dedicated **\_Measures** table (blank calculated table) — do not scatter them across fact tables.
- Use a consistent naming convention: `[Metric] [Modifier]` — e.g. `Revenue YTD`, `Revenue PY`, `Revenue vs Budget %`.
- Document complex measures with inline comments using `--`.
