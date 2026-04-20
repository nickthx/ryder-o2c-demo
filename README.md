# Order-to-Cash Dashboard Demo

A Power BI dashboard built on a synthetic Accounts Receivable dataset, demonstrating the kind of O2C analysis a Finance Data Analyst would own day-to-day.

## What's here

- **`ryder-o2c-demo.pbix`** — the Power BI Desktop file
- **`ryder-o2c-demo.csv`** — 30 synthetic invoices across Enterprise, Mid-Market, and SMB customer segments (May 2025 – April 2026)
- **Two page screenshots** showing the finished dashboard

## The dashboard

### Page 1 — O2C Health

![O2C Health page](ryder-o2c-health.png)

Three KPIs across the top: Total AR outstanding, weighted-average DSO, and % of invoices past 60 days. Below, two charts break the story down by customer segment and show the aging trend over time.

### Page 2 — Collections Watchlist

![Collections Watchlist page](ryder-collections-watchlist.png)

Open invoices only, sorted by DSO descending. Filterable by segment. This is the "who do we call today" view.

## What the dashboard shows

- Enterprise customers drive ~60% of AR but pay the slowest (avg DSO ~80 days)
- SMB pays fastest (avg DSO ~20 days) but carries minimal balance
- ~20% of invoices are past 60 days — concentrated in recent Enterprise deals

## Build notes

- Calculated columns in DAX: `DSO`, `Status`, `Aging_Bucket`
- Measures: `Total AR` (filtered to Open), `Weighted DSO`, `% Past Due`
- Data is synthetic — no PII risk
