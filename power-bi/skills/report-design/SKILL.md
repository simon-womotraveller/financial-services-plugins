---
name: report-design
description: "Design Power BI report pages for financial services audiences: executive dashboards, drillthrough detail pages, and variance analysis views. Covers visual selection, layout principles, colour themes, bookmarks, and accessibility. Use when: user is designing a new report page, choosing between visual types, building a dashboard for executives or portfolio managers, or wants a report layout plan. Not for DAX or data model tasks."
---

# Power BI Report Design

## Design Principles — Read Before Laying Out Any Page

- **One message per page** — each report page should answer one question. If it answers two, split it.
- **Top-left to bottom-right reading order** — place the most important KPI or headline number top-left.
- **Limit visuals to 8 per page** — more than 8 visuals causes visual clutter and slows render time.
- **Consistent grid alignment** — snap all visuals to a grid; use Format → Align and Distribute.
- **Never use 3D charts** — they distort perception of values; use flat bar or line charts.
- **Colour is meaning, not decoration** — use colour sparingly and consistently (green = positive/on-target, red = negative/below-target, grey = context).
- **All interactive elements must be labelled** — buttons, bookmarks, and drillthrough targets need visible tooltips or labels.

---

## Step 1: Understand the Audience and Purpose

Before designing any page, confirm:

| Question | Implication |
|---|---|
| Who is the primary audience? | Exec → fewer visuals, larger text; Analyst → more detail |
| What decision does this page inform? | Determines the headline KPI |
| What time period is default? | Sets slicer defaults |
| Is this self-service or fixed? | Affects slicer and filter panel usage |
| Mobile consumption needed? | Requires a mobile layout variant |

---

## Step 2: Page Type Templates

### Executive Dashboard (1 page, summary view)

```
┌─────────────────────────────────────────────────────┐
│  Page Title + Period Slicer                [Logo]   │
├──────────┬──────────┬──────────┬──────────────────── │
│  KPI Card│  KPI Card│  KPI Card│  KPI Card          │
│ Revenue  │ EBITDA % │ Net Debt │ Pipeline            │
├──────────┴──────────┴──────────┴───────────┬────────┤
│                                             │        │
│   Revenue by Month (Column chart)          │ Rev by │
│   + Budget line overlay                    │ Region │
│                                             │ (Map   │
│                                             │  or    │
│                                             │  Bar)  │
├─────────────────────────────────────────────┴────────┤
│  Revenue by Product (Horizontal bar, sorted desc)   │
└──────────────────────────────────────────────────────┘
```

### Variance / P&L Analysis Page

```
┌─────────────────────────────────────────────────────┐
│  Title: P&L vs Budget    [Period Slicer] [BU Slicer]│
├──────────────────────────────┬──────────────────────┤
│  P&L Matrix (rows: line      │  Variance waterfall  │
│  items; cols: Actual, Budget,│  chart (bridge from  │
│  Variance $, Variance %)     │  budget to actual)   │
├──────────────────────────────┴──────────────────────┤
│  Trend: Key line items over last 12 months (Line)   │
└──────────────────────────────────────────────────────┘
```

### Drillthrough Detail Page (accessed from summary)

```
┌─────────────────────────────────────────────────────┐
│  ← Back button   [Entity Name — from drillthrough]  │
├──────────┬──────────────────────────────────────────┤
│ KPI Cards│  Time-series chart for selected entity   │
│ (3-4)    │                                          │
├──────────┴──────────────────────────────────────────┤
│  Detail table (all transactions / positions)        │
└──────────────────────────────────────────────────────┘
```

---

## Step 3: Visual Selection Guide

| Use Case | Recommended Visual | Avoid |
|---|---|---|
| Headline metric + trend | KPI card or Card (new) | Gauge |
| Time series comparison | Line chart | Area chart (obscures lines) |
| Actuals vs budget (same period) | Clustered bar or bullet chart | Pie chart |
| Waterfall / bridge | Waterfall chart | Stacked bar for variances |
| Ranking (top N) | Horizontal bar chart (sorted) | Vertical bar (labels truncate) |
| Hierarchical breakdown | Matrix with row expand/collapse | Nested pie / donut |
| Geographic distribution | Filled map or Azure map | Symbol map for dense data |
| Correlation | Scatter plot | Line chart |
| Detailed data | Matrix or Table | Cluttered card grid |

---

## Step 4: Colour and Theme

### Financial Services Colour Palette

| Semantic use | Colour | Hex |
|---|---|---|
| Primary brand / selected | Dark blue | #003366 |
| Positive / on-target | Green | #217346 |
| Negative / below target | Red | #C00000 |
| Neutral / context | Mid grey | #737373 |
| Background | Off-white | #F5F5F5 |
| Grid lines / borders | Light grey | #D9D9D9 |
| Text — primary | Near black | #1A1A1A |
| Text — secondary | Dark grey | #595959 |

Apply as a theme JSON file (View → Themes → Customise current theme → save as JSON) so it applies consistently across all reports.

### Colour rules
- Never use red and green as the only distinguishing colours — add labels or icons for accessibility.
- Limit to **3 colours per chart** unless showing many categories (use grey for all-but-focus pattern).
- Highlight the selected / focus series; grey out comparison series.

---

## Step 5: Slicers and Filters

| Control type | When to use |
|---|---|
| Date slicer (between) | Date range selection — default to current year |
| Dropdown slicer | Single-select categorical (e.g. Business Unit) |
| Tile slicer | Toggle between 2–5 options (e.g. Actuals / Budget / Forecast) |
| Sync slicers | Same slicer value across multiple pages (View → Sync slicers) |
| Report-level filter | Persistent filters the user shouldn't change (e.g. exclude test data) |
| Drillthrough filter | Auto-populated from source page; expose as read-only on detail page |

---

## Step 6: Bookmarks and Navigation

Use bookmarks to create page-level toggle states (e.g. chart view vs table view, or YTD vs monthly):

1. Set up two visual states on the page.
2. Capture a bookmark for each state (View → Bookmarks → Add).
3. Assign bookmarks to buttons (Format → Action → Type: Bookmark).
4. Group the toggle buttons and align them top-right of the page.

Navigation between pages: use **Page navigation buttons** (Insert → Buttons → Page navigation) rather than text links — they update automatically if pages are reordered.

---

## Step 7: Accessibility Checklist

Before publishing:

- [ ] All visuals have **alt text** (Format → General → Alt text — use dynamic DAX expression where possible)
- [ ] Reading order set in Selection pane (View → Selection) — top to bottom matches logical reading order
- [ ] Colour contrast ratio ≥ 4.5:1 for text on background
- [ ] No information conveyed by colour alone — always add data labels or icons
- [ ] All interactive buttons have tooltips
- [ ] Tab order navigates logically for keyboard users

---

## Step 8: Performance Checklist

- [ ] Fewer than 8 visuals per page
- [ ] No visuals with unlimited row returns — set Top N filters on tables
- [ ] Disable "Show items with no data" unless required
- [ ] Turn off cross-highlight on visuals that don't benefit from it (Format → Edit interactions)
- [ ] Use Performance Analyser (View → Performance analyser) to identify slow visuals — target < 1 second per visual
- [ ] Avoid card visuals with complex DAX — pre-calculate the value in the model where possible

---

## Important Notes

- Design at **1280 × 720** (widescreen 16:9) — the default Power BI canvas size and most common consumption resolution.
- Provide a **tooltip page** for any chart where users need context without a drillthrough — set the page type to Tooltip (Format → Page information → Page type).
- Always test the report in the **Power BI Service** after publishing — rendering can differ from Desktop.
- Lock the report layout after finalising (View → Lock objects) to prevent accidental repositioning.
