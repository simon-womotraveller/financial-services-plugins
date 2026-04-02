# Power BI Plugin

Power BI productivity tools for financial services professionals. Covers the full report-building lifecycle: data modelling, DAX measure authoring, Power Query transformations, report layout design, and workspace deployment.

## Install

```bash
claude plugin marketplace add anthropics/financial-services-plugins
claude plugin install power-bi@financial-services-plugins
```

## Commands

| Command | What it does |
|---|---|
| `/power-bi:dax-measure` | Write, debug, or optimise a DAX measure or KPI |
| `/power-bi:data-model` | Design or review a Power BI semantic data model |
| `/power-bi:power-query` | Write or debug a Power Query (M) transformation |
| `/power-bi:report-design` | Design a report page layout and choose the right visuals |
| `/power-bi:publish` | Run the pre-publish checklist and deploy to a workspace |

## Skills

| Skill | Triggers on |
|---|---|
| `dax-authoring` | DAX measures, CALCULATE, time intelligence, KPIs, YTD, variance, DIVIDE |
| `data-modeling` | star schema, fact table, dimension, relationship, date table, cardinality |
| `power-query` | Power Query, M language, data transformation, query folding, merge, append |
| `report-design` | report layout, visual selection, dashboard, drillthrough, bookmarks, theme |
| `publish-deploy` | publish, workspace, RLS, row-level security, gateway, refresh, deployment pipeline |

## Relationship to Claude for Office

This plugin is **separate** from the `claude-in-office` plugin. `claude-in-office` handles the IT/admin setup of the Claude add-in for Microsoft Office applications (Excel, Word, Outlook). This plugin focuses on **Power BI-specific** workflows — DAX, semantic models, Power Query, and the Power BI Service — which use a completely different extensibility model and are not covered by the Office add-in.
