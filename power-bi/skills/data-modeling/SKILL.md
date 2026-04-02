---
name: data-modeling
description: "Design and review Power BI semantic data models for financial services. Covers star schema design, relationship cardinality, date tables, role-playing dimensions, and performance optimisation. Use when: user is building a new data model, reviewing an existing model for correctness, experiencing slow query performance, or seeing wrong totals caused by relationship issues. Not for writing DAX or Power Query."
---

# Power BI Semantic Data Model Design

## Critical Rules — Read Before Designing Any Model

- **Always use a star schema** — fact tables at the centre, dimension tables around them. Snowflake schemas degrade DAX performance and complicate relationships.
- **One active relationship per table pair** — multiple relationships between the same two tables require `USERELATIONSHIP()` in DAX for the inactive ones.
- **Filter flow goes from dimension to fact** — single-direction relationships from dimension → fact unless you have a specific bidirectional requirement with understood side-effects.
- **Every model must have a date table** — mark it as a Date Table in Power BI; it must contain a contiguous range of dates with no gaps.
- **Remove unused columns** before publishing — unused columns increase model size and slow queries.
- **Never use text columns as join keys** — use integer surrogate keys; text key matching is slower and error-prone.

---

## Step 1: Understand the Reporting Requirements

Before designing tables, confirm:

| Question | Why it matters |
|---|---|
| What metrics are needed? | Identifies fact table columns |
| What dimensions slice the metrics? | Identifies dimension tables |
| What is the lowest grain of analysis? | Sets fact table grain |
| What time periods need comparison? | Confirms Date table requirements |
| Are there multiple subject areas (e.g. P&L + AUM)? | Signals need for separate fact tables |
| What are the row counts? | Import vs DirectQuery decision |

---

## Step 2: Identify Fact and Dimension Tables

### Fact Tables
Contain measurable, additive numeric values. Each row = one event or snapshot at the defined grain.

| Common Fact Table | Grain | Key Measures |
|---|---|---|
| FactRevenue | Daily revenue by product / region | Revenue, Units Sold |
| FactBudget | Monthly budget by cost centre | Budgeted Amount |
| FactPositions | Daily portfolio position | NAV, Shares, Cost Basis |
| FactTrades | Per-trade | Notional, P&L, Fees |
| FactHeadcount | Monthly headcount snapshot | FTE, Cost |

### Dimension Tables
Contain descriptive attributes used for filtering, grouping, and labelling.

| Common Dimension | Key Attributes |
|---|---|
| DimDate | Date, Year, Quarter, Month, Week, Fiscal Period, Is Holiday |
| DimClient | Client ID, Name, Segment, Region, AUM Tier |
| DimProduct | Product ID, Name, Asset Class, Strategy, Fee Tier |
| DimCostCentre | CC Code, Name, Division, Business Unit |
| DimEmployee | Employee ID, Name, Title, Team, Manager |
| DimDeal | Deal ID, Name, Status, Type, Size Tier |

---

## Step 3: Design the Star Schema

```
                  DimDate
                     │
DimCostCentre ── FactRevenue ── DimClient
                     │
                  DimProduct
```

Rules:
- Each dimension connects to the fact on a **many-to-one** relationship (many fact rows → one dimension row).
- The fact table holds **foreign keys only** — no descriptive text.
- Dimension tables hold **no numeric measures** — those stay in the fact.

---

## Step 4: Date Table Requirements

The Date table is the most critical dimension. It must:

1. Contain **one row per calendar day** with no gaps, spanning at least the full range of dates in all fact tables plus a buffer year on each side.
2. Be **marked as a Date Table** (Table Tools → Mark as Date Table → select the Date column).
3. Include fiscal calendar columns if the business uses a fiscal year that differs from calendar year.

### Minimum required columns

| Column | Type | Example |
|---|---|---|
| Date | Date | 2024-03-15 |
| Year | Integer | 2024 |
| Quarter | Integer | 1 |
| Quarter Label | Text | Q1 FY2024 |
| Month Number | Integer | 3 |
| Month Name | Text | March |
| Week Number | Integer | 11 |
| Day of Week | Integer | 5 |
| Is Weekday | Boolean | TRUE |
| Fiscal Year | Integer | 2024 |
| Fiscal Quarter | Integer | 3 |
| Fiscal Month | Integer | 9 |

### Generate in Power Query (M)
```m
let
    StartDate = #date(2018, 1, 1),
    EndDate   = #date(2030, 12, 31),
    DateList  = List.Dates(StartDate, Duration.Days(EndDate - StartDate) + 1, #duration(1,0,0,0)),
    DateTable = Table.FromList(DateList, Splitter.SplitByNothing(), {"Date"}),
    TypedDate = Table.TransformColumnTypes(DateTable, {{"Date", type date}}),
    AddYear   = Table.AddColumn(TypedDate, "Year",  each Date.Year([Date]),  Int64.Type),
    AddMonth  = Table.AddColumn(AddYear,   "Month Number", each Date.Month([Date]), Int64.Type),
    AddMonthName = Table.AddColumn(AddMonth, "Month Name", each Date.MonthName([Date]), type text),
    AddQtr    = Table.AddColumn(AddMonthName, "Quarter", each "Q" & Text.From(Date.QuarterOfYear([Date])), type text)
in
    AddQtr
```

---

## Step 5: Relationships and Cardinality

### Cardinality Options

| Cardinality | When to use |
|---|---|
| Many-to-One (*:1) | Standard fact-to-dimension — most common |
| One-to-One (1:1) | Two tables at the same grain (e.g. bridge/extended dimension) |
| Many-to-Many (*:*) | Budget vs actuals at different grain; use carefully — requires bridge table or shared dimension |

### Cross-filter Direction

| Direction | When to use |
|---|---|
| Single (dimension → fact) | Default; always start here |
| Both | Only when slicing a fact by another fact via a shared dimension; document explicitly |

### Many-to-Many Warning
Many-to-many relationships can cause unexpected double-counting. Prefer a **bridge table** or **shared dimension** approach:

```
DimCurrency ──(1:*)── BridgeCurrencyRate ──(*:1)── DimDate
```

---

## Step 6: Role-Playing Dimensions

When a fact table has multiple date foreign keys (e.g. trade date, settlement date, maturity date), create **separate relationship copies** of DimDate using calculated tables:

```dax
DimSettlementDate = DimDate
DimMaturityDate   = DimDate
```

Connect each to its respective fact key. In DAX, use `USERELATIONSHIP()` to activate the inactive relationship within a specific measure.

---

## Step 7: Performance Optimisation Checklist

Before publishing:

- [ ] Remove all columns not used in reports or DAX
- [ ] Remove all rows outside the reporting date range
- [ ] Set correct data types — integer keys, date columns as Date (not DateTime)
- [ ] Turn off "Auto date/time" in Options → Data Load (it creates hidden tables that inflate model size)
- [ ] Use integer surrogate keys, not GUIDs or text strings, as relationship keys
- [ ] Avoid calculated columns for high-cardinality values — prefer measures
- [ ] Verify no bidirectional relationships on large tables
- [ ] Use aggregation tables for large DirectQuery fact tables (> 10M rows)

---

## Step 8: Model Documentation

After designing, produce a model summary:

```
Model: [Name]
Refresh mode: Import / DirectQuery / Composite
Fact tables: [list with row counts and grain]
Dimension tables: [list]
Date range: [start] to [end]
Relationships: [count] — all single-direction unless noted
Known many-to-many: [list or "none"]
Role-playing dimensions: [list or "none"]
```

---

## Important Notes

- Import mode is preferred for most financial reporting models up to ~100M rows — faster query performance.
- DirectQuery is required for real-time data (e.g. live trading positions) but significantly limits DAX capabilities.
- Composite models (mix of Import and DirectQuery) can bridge the gap but require careful design.
- Power BI enforces a single active relationship per table pair — design around this from the start, not as an afterthought.
