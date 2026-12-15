# Accounts Payable Dashboard (Power BI)

A 10-page Power BI report that gives a finance head a full view of accounts payable (AP): what is owed, what is overdue, who it is owed to, and where controls are weak. It rebuilds an earlier Excel AP dashboard that covered Closed POs only, and widens it to every non-cancelled PO.

- **Audience:** finance head
- **Currency:** INR
- **As-of date:** 31 Dec 2024 (one `Report Date` measure drives all aging)
- **Source:** `Dataset_Procurement.xlsx` (5,200 PO lines, PO dates 2022 to 2024, 15 suppliers, 14 countries, 10 categories, 10 departments)

<!-- Add screenshots here: Overview, Liability & Aging, Controls & Compliance -->

## Headline findings

All figures are INR, all years, non-cancelled POs unless stated.

| Measure | Value | Note |
| --- | --- | --- |
| Total Spend | 76.68bn | Includes tax |
| Paid | 29.32bn | |
| Outstanding AP | 47.36bn | 22.34bn on Closed POs, 25.02bn (53%) on Open and Disputed POs |
| Overdue AP | 13.29bn | 28.05% of Outstanding, by Payment Status flag |
| On Hold | 10.27bn | 13.4% of spend |
| 3-Way Match | 46.01% | 17.66% of invoices have no match, carrying 11.8bn of Outstanding |
| Maverick spend | 7.97bn | 589 POs, all with three Tier 3 suppliers |
| Cancelled POs | 10.30bn | 551 POs, 11.8% of all PO spend (86.98bn); shown on PO Pipeline only |

**Main message:** the Excel dashboard showed 22.34bn outstanding. The full figure is 47.36bn, because over half of it sits on Open and Disputed POs the Closed-only view never counted.

## Pages

| # | Page | Scope | What it shows |
| --- | --- | --- | --- |
| 1 | Overview | Not Cancelled | Headline cards, aging, payment status, top 5 suppliers, monthly spend, and a "Where to act first" panel |
| 2 | Closed PO | Closed only | Same layout, reconciling to the original Excel dashboard |
| 3 | Liability & Aging | Not Cancelled | Overdue, past due (derived), On Hold, Disputed, aging by supplier, top 10 overdue POs |
| 4 | Suppliers & Exposure | Not Cancelled | Supplier scorecard, risk, tier, country map, currency mix, top 5 share |
| 5 | Controls & Compliance | Not Cancelled | 3-way match, no match, maverick and single-source spend |
| 6 | Budget & Savings | Not Cancelled | Budget vs net spend, savings, overspend |
| 7 | PO Pipeline | All POs | PO status mix and Cancelled spend by supplier, department and month |
| 8 | Notes | n/a | Report basis, scope by page, definitions, data limits, how to use |
| 9 | Tooltip-Supplier | Hidden | Supplier tooltip |
| 10 | Supplier Details | Hidden | Drill-through profile for one supplier |

## Data model

- **Tables:** `Data` (PO lines), `FX`, `Calendar` (marked as the date table).
- **Relationships:** `Data` to `FX` (many-to-one on `FX Key`); `Data[PO Date]` to `Calendar[Date]`.
- **FX:** rates are INR per 1 unit of foreign currency (GBP, EUR, USD, JPY, AUD). `FX Key` is the PO month plus currency (for example `2022-01-GBP`). All 5,200 lines find a rate.
- **Key calculated columns:** `Amount INR (inc tax)`, `Payment Days`, `Due Date` (actual delivery plus payment terms), `Is Open AP`, `Aging Bucket`, `Aging Sort`, `Budget INR (ex tax)`, `Net Spend INR (ex tax)`, `Savings INR`.
- **Key measures:** `Total Spend`, `Total Amount Paid`, `Outstanding AP`, `Overdue AP`, `Overdue %`, `Past Due AP (Derived)`, `On Hold Amount`, `Disputed Amount (Open)`, `3-Way Match %`, `Maverick Spend`, `Single-Source Spend`, `Supplier Rank`, `Top 5 share %`, `Savings %`, `Report Date`.

## Design decisions

1. **Two "overdue" figures, kept apart.** The headline Overdue AP uses the Payment Status flag (13.29bn, 28.05%). A second figure, Past Due AP (Derived), uses the derived due date (44.59bn, 94.1%) and is used for aging only. The data has no invoice or payment dates and its statuses do not follow dates, so the derived figure is indicative, not real payment behaviour.
2. **Payment Status is the source of truth.** Invoice Status contradicts it (for example 206 rows are Invoice "Overdue" but Payment "Paid"), so Invoice Status filters nothing.
3. **Measures are scope-neutral.** A condition on a column inside a measure overrides a page filter on the same column, which caused wrong totals during the build. Scope is set in each page's Filters pane instead: Closed PO = Closed, PO Pipeline = all POs, every other page = not Cancelled. The exceptions are the measures that name a status on purpose (Cancelled Spend, Overdue AP).
4. **One `Report Date` measure** replaces typed dates in the aging columns and derived measures. Changing it to 31 Dec 2025 moved every open invoice into 90+, which confirmed no typed date was left.
5. **Tax basis is explicit in the names.** Total Spend includes tax. Budget, Net Spend and Savings exclude tax, so budget comparisons never use Total Spend.
6. **Supplier Status text, not Supplier Tier.** Tier is numeric and Power BI sums it in tables. Tier and Status carry the same information.
7. **Dates parsed with the English (India) locale** after a day/month swap was found in the source dates and fixed.
8. **Targets are illustrative.** Overdue % at or below 10% and 3-Way Match at or above 80% are labelled "illustrative, to be agreed" on the cards.

## Control totals

Each page was reconciled to these totals against the source data (Year slicer on all years, INR billions).

| Page | Control totals |
| --- | --- |
| Overview | Total Spend 76.68; Invoice Count 4,649; Paid 29.32; Outstanding 47.36; Overdue 13.29; Past Due (derived) 44.59; On Hold 10.27 |
| Closed PO | Total Spend 51.65; Invoice Count 3,094; Outstanding 22.34; Overdue % 29.50%; 3-Way Match 64.35% |
| Liability & Aging | Disputed (Open) 2.88; Outstanding by PO year 16.2 / 16.0 / 15.1 |
| Suppliers & Exposure | 15 suppliers; On-Time Delivery 64.2%; High-Risk Exposure 4.3%; Top 5 Share 40.6% |
| Controls & Compliance | 3-Way 46.01%; No Match 17.66%; Maverick 10.39%; Single-Source 12.31% |
| Budget & Savings | Budget 79.33; Net Spend 71.13; Savings 8.20 (10.34%); Overspend 1.44 |
| PO Pipeline | Total Spend 86.98; Cancelled 10.30; 5,200 invoices |

## Data limits

- No invoice or payment dates, so days payable outstanding (DPO), on-time payment rate and early-payment discounts cannot be calculated.
- Statuses are independent of dates, so about 94% of Outstanding shows as past due and about 86% as 90+ days by derived due date.
- Paid rows exist only on Closed POs; Open and Disputed POs have none.
- About half of the amount flagged Disputed is on invoices already paid, so the Disputed card counts unpaid invoices only.
- No cancellation date, so Cancelled spend is trended by PO date.

## How to use

- **Year slicer** filters every page. The "Where to act first" text on Overview is static and covers all years.
- **Tooltip:** hover over a supplier in a chart to see its country, department, terms, risk and tier.
- **Supplier drill-through:** in Power BI Desktop, CTRL+click "Select A Supplier to Analyze" on Overview, Liability & Aging or Suppliers & Exposure. Use the Back button to return.

## Opening the report

Open `AP Dashboard.pbix` in Power BI Desktop. The report is not published to the Power BI service.
