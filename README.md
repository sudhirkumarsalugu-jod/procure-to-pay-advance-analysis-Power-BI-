# Accounts Payable Executive Dashboard (Power BI)

A Power BI report that shows a finance head where the accounts payable (AP) liability sits, how old it is, which suppliers and controls drive the risk, and how spend compares with budget. It rebuilds an existing Excel dashboard that covered **Closed POs only** and widens it to every PO status, which surfaced about **25bn of liability** the Excel view never showed.

> All amounts are in INR. Report "as of" date: **31 Dec 2024**. Data: 5,200 PO lines, PO dates 1 Jan 2022 to 31 Dec 2024, 15 suppliers, 14 countries.

<!-- Add screenshots to docs/screenshots/ and uncomment:
![Overview](docs/screenshots/overview.png)
![Supplier Details drill-through](docs/screenshots/supplier-details.png)
-->

## Headline findings

| Finding | Value |
|---|---|
| Outstanding AP (non-cancelled) | 47.36bn of 76.68bn spend |
| Sitting on Open and Disputed POs (outside the Excel dashboard's scope) | 25.02bn, about 53% of Outstanding |
| Top 5 suppliers' share of Outstanding | 40.6% |
| On Hold | 10.27bn |
| Cancelled POs | 10.30bn across 551 POs |
| Maverick spend | 7.95bn, all with three Tier 3 suppliers |
| Three-way match rate | 46.01% of invoices |
| Savings against budget | 8.20bn (10.34%), with 778 POs over budget |

## Report pages

| Page | Scope | What it shows |
|---|---|---|
| Overview | Not Cancelled | Total Spend, Invoice Count, Paid, Outstanding AP, On Hold, Past Due %; aging, payment status, PO status, monthly trend, Top 5 suppliers |
| Closed PO | Closed only | Same layout, reconciled to the original Excel dashboard |
| Liability & Aging | Not Cancelled | Outstanding, Overdue, Not Yet Due, On Hold, Disputed; aging matrix by supplier; chase list of top overdue POs |
| Suppliers & Exposure | Not Cancelled | Supplier scorecard; exposure by risk, tier, country (map) and currency |
| Controls & Compliance | Not Cancelled | 3-way match, no match, maverick and single-source spend |
| Budget & Savings | Not Cancelled | Budget vs net spend, savings %, overspend, top overspend POs |
| PO Pipeline | All POs | Count and value by PO status including Cancelled |
| Notes | n/a | Scope per page, definitions, data limits |
| Supplier Details (hidden) | Not Cancelled | Drill-through page: one supplier's KPIs, splits and open-invoice list |
| Tooltip-Supplier (hidden) | Not Cancelled | Report-page tooltip: Outstanding AP by PO status on hover |

**Interactivity:** a report-page tooltip on supplier, country, department, payment terms, risk and tier visuals; a "Click Here to Analyze" button that drills through to Supplier Details (CTRL+click in Power BI Desktop); a Year slicer on every page.

## Data model

- **Data** (5,200 PO lines, 56 columns), **Calendar** (1,096 days, marked as the date table) and **FX** (180 rows: 36 months x 5 currencies).
- Relationships: Data to FX (many-to-one on `FX Key`), Data[PO Date] to Calendar[Date].
- `FX Key` is built in Power Query as `YYYY-MM-Currency` from the PO date and currency (e.g. `2022-01-GBP`).

### Currency conversion

All source values are in local currency (GBP, EUR, USD, JPY, AUD). Each line is converted to INR at the rate for its **PO month and currency**, taken from the FX table (INR per 1 unit of foreign currency).

```DAX
Amount INR = Data[Line Total Inc Tax] * RELATED(FX[FX Rate])
```

### Key columns and measures

```DAX
Due Date = Data[Actual Delivery] + Data[Payment Days]   -- Payment Days: SWITCH on Net 30 / 45 / 60

Is Open AP =
IF(Data[PO Status] <> "Cancelled" && Data[Payment Status] <> "Paid", 1, 0)

Supplier Rank = RANKX(ALLSELECTED(Data[Supplier Name]), [Outstanding AP])

Top 5 Share % =
DIVIDE(
    SUMX(VALUES(Data[Supplier Name]), IF([Supplier Rank] <= 5, [Outstanding AP], 0)),
    [Outstanding AP]
)

Spend % of Total =
DIVIDE([Total Spend], CALCULATE([Total Spend], ALL(Data[PO Status])))
```

Other measures: Total Spend, Outstanding AP, Overdue AP (Due Date before 31 Dec 2024), Not Yet Due, Past Due %, On Hold, Disputed (Open), 3-Way Match %, Maverick %, Single-Source %, On-Time Delivery %, High-Risk Exposure, Savings % and Overspend.

## Design decisions

- **Scope lives in page filters, not in measures.** A condition on a column inside a measure overrides a page filter on that column, which produced wrong cards twice. Measures are scope-neutral; Closed PO filters to Closed, PO Pipeline has no status filter, and every other page filters to "not Cancelled".
- **Budget uses net spend.** Budget fields exclude tax and Total Spend includes it, so budget comparisons use Line Net.
- **Aging buckets sort on a numeric key built from the due-date logic**, not from the bucket text, to avoid a circular dependency.
- **Every page was reconciled to control totals** from the source data before moving on.

## Data challenges and how they were handled

| Challenge | Handling |
|---|---|
| Day and month swapped for dates where both parts are 12 or less (e.g. 06/02/2024 read as 2 June) | Converted all date columns, including Calendar[Date], with locale English (India) |
| No invoice or payment dates | Derived Due Date from actual delivery plus payment terms; DPO and on-time payment rate are not reported |
| Invoice Status and Payment Status conflict (206 rows Invoice "Overdue" but "Paid") | Payment Status is the source of truth |
| Statuses are independent of dates, so about 94% of Outstanding shows as past due | Kept as modelled and documented on the Notes page as a data property |
| Half of the "Disputed" amount is on invoices already paid | The Disputed card counts unpaid invoices only |
| Supplier Tier and Supplier Status carry identical information | Used one |

## How to use

1. Open `AP_Dashboard.pbix` (name yours) in [Power BI Desktop](https://powerbi.microsoft.com/desktop/), which is free.
2. Use the navigation bar and the Year slicer.
3. Hover over a supplier, country, department, payment terms, risk or tier visual for the tooltip.
4. Select a supplier, then CTRL+click **Click Here to Analyze** to open Supplier Details. Use the Back button to return.

## Limitations

- The report was built and checked in Power BI Desktop and has not been published to the Power BI service.
- Aging and overdue figures depend on derived due dates (see data challenges).
- Cancelled spend is shown by PO date because the data has no cancellation date.

## Repository structure

```
.
├── AP_Dashboard.pbix
├── Dataset_Procurement.xlsx      # add only if you are allowed to share it
├── docs/
│   └── screenshots/
└── README.md
```

## Skills demonstrated

Power BI data modelling, Power Query, DAX (calculated columns, filter context, ranking), currency conversion, report design, tooltips and drill-through, data reconciliation and documentation.
