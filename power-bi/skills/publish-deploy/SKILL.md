---
name: publish-deploy
description: "Deploy Power BI reports to workspaces, configure row-level security, set up scheduled refresh, and govern workspace access for financial services environments. Use when: user is publishing a report for the first time, setting up RLS for sensitive financial data, configuring a gateway, running through a deployment pipeline (dev/test/prod), or managing workspace permissions. Not for DAX, Power Query, or report design tasks."
---

# Power BI Publish & Deployment

## Critical Rules — Read Before Any Deployment

- **Never publish directly to a production workspace** — always publish to dev, validate, then promote through the deployment pipeline.
- **All reports containing MNPI or client data must have RLS configured** before the first publish.
- **Sensitivity labels must be applied** before publishing to the Service — match the label on the underlying data source.
- **Gateway must be configured and tested** before scheduling refresh for on-premises or VNet data sources.
- **Workspace Premium capacity is required** for deployment pipelines, paginated reports, and large dataset refresh.

---

## Step 1: Pre-Publish Checklist

Run through this checklist before clicking Publish in Power BI Desktop:

### Model
- [ ] All unused columns and tables removed
- [ ] Data types set correctly on all columns
- [ ] Date table marked as Date Table
- [ ] Auto date/time disabled (Options → Data Load)
- [ ] All relationships correct — no accidental bidirectional relationships
- [ ] Measure table (`_Measures`) exists and all measures are organised within it

### Report
- [ ] Report title and subtitle present on every page
- [ ] Period slicer defaults set (e.g. current year)
- [ ] No visuals showing "Cannot display visual" or "(Blank)" as default
- [ ] Drillthrough pages have a Back button
- [ ] Alt text set on all visuals
- [ ] Sensitivity label set: File → Properties → Sensitivity label

### Data
- [ ] Refresh runs without errors in Desktop
- [ ] Row counts match source system for the validation period
- [ ] Key KPIs validated against agreed reference figures

---

## Step 2: Publish to Workspace

```
Power BI Desktop → Home → Publish → Select workspace → Publish
```

Choose the **development workspace** first. Never publish directly to the production workspace.

### Workspace naming convention

| Environment | Workspace Name Pattern | Access |
|---|---|---|
| Development | `[Team] Reports — DEV` | Report authors only |
| Test / UAT | `[Team] Reports — TEST` | Authors + business reviewers |
| Production | `[Team] Reports` | All consumers (view-only) |

---

## Step 3: Row-Level Security (RLS)

RLS restricts data visibility per user. Configure in Power BI Desktop before publishing.

### Static RLS (fixed role per user group)
```
Modelling tab → Manage roles → New role → Define DAX filter
```

Example — Regional filter:
```dax
-- Role: EMEA_Only
-- Applied to DimRegion table:
[Region] = "EMEA"
```

### Dynamic RLS (data-driven — each user sees their own data)
```dax
-- Applied to DimEmployee table:
[Email] = USERPRINCIPALNAME ()
```

Dynamic RLS requires an Email (or UPN) column in the dimension table that matches Azure AD user principal names.

### Assign users to roles (in Power BI Service)
```
Dataset → Security → [Role name] → Add members (Azure AD users or groups)
```

Use **Azure AD security groups**, not individual users — easier to maintain as headcount changes.

### Test RLS before going live
```
Dataset → Security → [Role] → Test as role
```
Verify that a test user in each role sees only the rows they should.

---

## Step 4: Scheduled Refresh Configuration

### Prerequisites
- Dataset published to the Service
- Gateway configured if source is on-premises or inside a VNet
- Service account credentials stored in Data source credentials

### Configure refresh schedule
```
Dataset → Settings → Scheduled refresh → On
```

| Setting | Recommended value |
|---|---|
| Refresh frequency | Daily (or match source update cadence) |
| Time zone | Match the business's local timezone |
| Refresh times | Off-peak hours (e.g. 06:00 local time) |
| Send refresh failure notifications | Email dataset owner + team DL |
| Keep refresh history | At least 30 days |

### Gateway setup (on-premises sources)

1. Install On-premises data gateway on a server with network access to the source.
2. Register the gateway in the Power BI Service (Settings → Manage gateways).
3. Add the data source to the gateway with the service account credentials.
4. In the dataset settings, map the dataset connection to the gateway data source.

For Azure SQL / Fabric sources, no gateway is required — use OAuth2 or service principal authentication directly.

---

## Step 5: Deployment Pipelines (DEV → TEST → PROD)

Deployment pipelines are available on Premium capacity workspaces.

### Setup
```
Power BI Service → Workspaces → [Dev workspace] → Deployment pipeline → Assign
```

Assign three workspaces to the three pipeline stages: Development, Test, Production.

### Deployment workflow

```
1. Publish from Desktop → DEV workspace
2. Test in DEV (data validation, RLS test, visual QC)
3. Deploy DEV → TEST via pipeline (keeps dataset connections, RLS, schedules)
4. Business sign-off in TEST
5. Deploy TEST → PROD via pipeline
6. Notify consumers via standard communication channel
```

### What deployment pipelines do NOT automatically carry over
- Data source credentials (must be re-entered in each stage)
- Refresh schedules (must be reconfigured in TEST and PROD)
- RLS member assignments (role definitions copy, but user assignments must be managed per-stage)

---

## Step 6: Workspace Governance

### Workspace roles

| Role | Can do | Assign to |
|---|---|---|
| Admin | Manage workspace, delete content, change access | Tech lead only |
| Member | Publish, edit, delete reports | Report authors |
| Contributor | Publish and edit reports, cannot delete | Junior authors |
| Viewer | View only | End consumers |

Use **Admin** role sparingly. Assign consumers the **Viewer** role.

### Endorsement
After a report is validated and in production, endorse the dataset:

```
Dataset → Settings → Endorsement → Certified (requires tenant-level certifier role)
                                 → Promoted (any owner can set this)
```

Certified datasets appear first in search and signal that data is governed and trustworthy.

### App publishing (for broad consumer distribution)
For reports consumed by > 20 people, publish a **Power BI App** rather than sharing the workspace directly:

```
Workspace → Create app → Configure navigation → Publish app → Share link
```

Apps give consumers a curated, read-only view of selected reports with a stable URL.

---

## Step 7: Post-Publish Validation Checklist

After every production deployment:

- [ ] Refresh runs successfully in the Service (check refresh history)
- [ ] All visuals load without errors in the browser
- [ ] RLS tested — at least one user from each role confirmed correct data visibility
- [ ] Sensitivity label visible in the report header
- [ ] Report appears in the correct app (if app-published)
- [ ] Refresh failure email notification confirmed working (trigger a deliberate failure in DEV)
- [ ] Report URL communicated to stakeholders

---

## Important Notes

- Power BI **XMLA endpoint** (Premium only) allows external tools (Tabular Editor, DAX Studio) to connect directly to the published semantic model — useful for advanced governance and documentation.
- Large datasets (> 1 GB compressed) require **Premium capacity** or **Fabric F-SKU** — Pro licence is insufficient.
- **Incremental refresh** dramatically reduces refresh duration for large fact tables — configure in Power Query using the reserved `RangeStart` / `RangeEnd` parameters before the first publish (cannot be added retroactively without republishing).
- Store all deployment decisions (workspace names, gateway names, refresh schedule, RLS roles) in a deployment runbook document alongside the .pbix file.
