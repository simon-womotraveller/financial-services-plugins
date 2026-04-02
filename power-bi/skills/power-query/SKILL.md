---
name: power-query
description: "Write and debug Power Query (M language) transformations for financial data ingestion and shaping. Covers connecting to common financial sources, cleaning messy data, shaping tables, merging queries, and enabling query folding. Use when: user needs to connect to a new data source, transform raw financial data, debug a Power Query error, or optimise slow refresh times. Not for DAX measures or data model design."
---

# Power Query (M Language) Transformations

## Critical Rules — Read Before Writing Any M Code

- **Always rename steps** from the default `#"Changed Type"` style to descriptive names — makes debugging easier.
- **Set data types explicitly on every column** — do not rely on automatic detection.
- **Never hard-code file paths or server names** — use Parameters instead.
- **Preserve query folding** where possible — transformations that fold to the source execute at the database, not in Power BI memory.
- **Disable load on staging queries** — only load the final shaped table into the model.
- **Always profile data** (View → Column quality / distribution / profile) before writing transformations.

---

## Step 1: Identify the Source

Confirm the data source type before writing any M:

| Source Type | M Function | Notes |
|---|---|---|
| SQL Server / Azure SQL | `Sql.Database()` | Supports query folding; use native SQL for complex transforms |
| Excel file | `Excel.Workbook()` | Specify sheet name; watch for merged cells |
| CSV / flat file | `Csv.Document()` | Set delimiter and encoding explicitly |
| SharePoint folder | `SharePoint.Files()` | Good for combining multiple period files |
| REST API / OData | `OData.Feed()` or `Web.Contents()` | May need authentication headers |
| Bloomberg / data vendor export | `Excel.Workbook()` or `Csv.Document()` | Often requires header-row removal and pivot/unpivot |
| Power BI dataflow | `PowerBI.Dataflows()` | Re-uses certified data in the same tenant |

---

## Step 2: Connect and Promote Headers

```m
let
    Source      = Sql.Database("server-name", "database-name"),
    Schema      = Source{[Schema="finance", Item="FactRevenue"]}[Data],
    TypedTable  = Table.TransformColumnTypes(Schema, {
                      {"DateKey",     Int64.Type},
                      {"ClientID",    Int64.Type},
                      {"Revenue",     Currency.Type},
                      {"CostCentre",  type text}
                  })
in
    TypedTable
```

For flat files where row 1 is a title and row 2 is headers:
```m
let
    Source          = Excel.Workbook(File.Contents(FilePath), null, true),
    Sheet           = Source{[Item="Revenue",Kind="Sheet"]}[Data],
    RemoveTitleRow  = Table.Skip(Sheet, 1),
    PromoteHeaders  = Table.PromoteHeaders(RemoveTitleRow, [PromoteAllScalars=true]),
    TypedTable      = Table.TransformColumnTypes(PromoteHeaders, {
                          {"Date",    type date},
                          {"Amount",  Currency.Type}
                      })
in
    TypedTable
```

---

## Step 3: Common Financial Data Cleaning Patterns

### Remove blank rows and error rows
```m
RemoveBlanks = Table.SelectRows(PreviousStep, each [Amount] <> null and [Amount] <> ""),
RemoveErrors = Table.RemoveRowsWithErrors(RemoveBlanks, {"Amount", "Date"})
```

### Parse dates from mixed formats
```m
ParseDate = Table.TransformColumns(Source, {
    {"ReportDate", each
        try Date.From(_, "en-US")
        otherwise Date.FromText(Text.From(_), [Format="dd/MM/yyyy"]),
        type date}
})
```

### Clean currency strings (e.g. "$1,234,567.89")
```m
CleanAmount = Table.TransformColumns(Source, {
    {"Revenue", each
        Number.From(Text.Remove(_, {"$", ",", " "})),
        Currency.Type}
})
```

### Unpivot multi-period columns to rows (common in budget exports)
```m
-- Source has columns: CostCentre, Jan-24, Feb-24, Mar-24, ...
Unpivoted = Table.UnpivotOtherColumns(Source, {"CostCentre", "Category"}, "Period", "Amount"),
ParsedPeriod = Table.AddColumn(Unpivoted, "Date",
    each Date.StartOfMonth(Date.FromText("01 " & [Period], [Format="dd MMM-yy"])),
    type date)
```

### Combine all files from a SharePoint folder (e.g. monthly P&L exports)
```m
let
    Source     = SharePoint.Files("https://tenant.sharepoint.com/sites/Finance", [ApiVersion=15]),
    FilterXLSX = Table.SelectRows(Source, each Text.EndsWith([Name], ".xlsx")),
    AddContent = Table.AddColumn(FilterXLSX, "Data",
                     each Excel.Workbook([Content], null, true)),
    ExpandData = Table.ExpandTableColumn(AddContent, "Data", {"Name", "Data"}),
    FilterSheet= Table.SelectRows(ExpandData, each [Name] = "P&L"),
    AllRows    = Table.Combine(List.Transform(FilterSheet[Data], each _))
in
    AllRows
```

---

## Step 4: Merges and Lookups

### Left join (equivalent of VLOOKUP)
```m
Merged = Table.NestedJoin(
    FactRevenue, {"ClientID"},
    DimClient,   {"ClientID"},
    "DimClient",
    JoinKind.LeftOuter
),
ExpandClient = Table.ExpandTableColumn(Merged, "DimClient",
    {"ClientName", "Segment", "Region"},
    {"ClientName", "Segment", "Region"})
```

### Anti-join (rows in left with no match in right — useful for data quality checks)
```m
UnmatchedRows = Table.NestedJoin(
    FactRevenue, {"ClientID"},
    DimClient,   {"ClientID"},
    "Unmatched",
    JoinKind.LeftAnti
)
```

---

## Step 5: Parameterisation

Always use parameters for environment-specific values (server, file path, date range).

```m
-- Create a Text parameter named "Environment" with values "DEV" / "PROD"
ServerName =
    if Environment = "PROD"
    then "prod-sql-server.database.windows.net"
    else "dev-sql-server.database.windows.net"
```

For date-range filtering with parameters:
```m
FilterDates = Table.SelectRows(Source, each [Date] >= StartDateParam and [Date] <= EndDateParam)
```

---

## Step 6: Query Folding — Do's and Don'ts

Query folding means the M transformation is translated into a SQL query and executed at the source. This dramatically speeds up refresh for large tables.

| Folds (keeps folding) | Breaks folding |
|---|---|
| `Table.SelectRows` (simple filters) | `Table.Buffer()` |
| `Table.SelectColumns` | Custom M functions |
| `Table.TransformColumnTypes` | `List.Generate()` |
| `Table.RenameColumns` | `Table.AddColumn` with complex M |
| Native SQL via `Value.NativeQuery()` | Joining a non-foldable query |

**Check if a step folds:** Right-click the step in Applied Steps → if "View Native Query" is available, the step folds.

For maximum performance on large SQL sources, push transformations into a native SQL view and reference it from Power Query:
```m
Source = Sql.Database("server", "db"),
CustomSQL = Value.NativeQuery(Source,
    "SELECT ClientID, SUM(Revenue) AS Revenue, CAST(DateKey AS DATE) AS Date
     FROM dbo.FactRevenue
     WHERE DateKey >= 20220101
     GROUP BY ClientID, DateKey",
    null, [EnableFolding=true])
```

---

## Step 7: Debugging Checklist

If a query errors or returns unexpected data:

1. Click each step in **Applied Steps** and check the preview — find the first step where data looks wrong.
2. Check **Column quality** (View → Column quality) — shows % valid, error, empty per column.
3. For type errors: check source data for mixed types (text in a numeric column), then add an explicit `try ... otherwise null` transformation.
4. For merge mismatches: check for trailing spaces and case differences on the key columns — use `Text.Trim(Text.Upper([Key]))` on both sides before merging.
5. For slow refresh: check if query folding is broken (see Step 6); add `Table.Buffer()` strategically only after confirmed non-folding steps.

---

## Important Notes

- Disable load (right-click query → "Enable load" to uncheck) on all staging/intermediate queries — only the final output queries should load into the model.
- Use **query groups** to organise queries: `_Parameters`, `_Staging`, `Sources`, `Final Tables`.
- Document non-obvious steps with a `// comment` above the step name.
- Incremental refresh requires the date filter parameters to be named exactly `RangeStart` and `RangeEnd` (Power BI reserved names).
