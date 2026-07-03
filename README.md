# Call Centre Performance Dashboard

An interactive Excel dashboard built to track call centre KPIs — call volume, handle time, customer satisfaction, and rep-level performance — using Power Pivot and DAX.

## Dashboard Preview

![Call Centre Performance Dashboard](dashboard-screenshot.png)

The dashboard includes:
- **KPI cards** — Calls, Amount, Duration, Avg. Rating, Happy Callers (with prior-period comparison)
- **Monthly Call Trend** — line chart of call volume across the year
- **Weekday Call Count** — bar breakdown by day of week
- **Female vs. Male Callers** by city (Cincinnati, Cleveland, Columbus)
- **Representative slicer** with % of calls, call rank, and amount rank
- **Total No. of Calls** and **Total Purchase Amount** by rep (R01–R05)
- **Rating distribution** (1–5 stars)
- **Customer-level detail table** by city, customer ID, and representative

## Overview

This project turns raw call log data into a live, filterable dashboard. Instead of static pivot tables, it uses a proper data model (Power Pivot) with DAX measures feeding KPI cards and charts that respond instantly to slicer selections.

## Files

| File | Description |
|---|---|
| `CallCentre_Performance_Dashboard.xlsx` | The full workbook — data, model, pivots, and dashboard |

## Structure

The workbook is organized across 4 sheets:

1. **Data** — raw source records for Calls and Customers, stored side by side
2. **Assets** — supporting visuals/images used on the dashboard
3. **Pivot Table** — pivot tables built from the data model, with DAX measures attached
4. **Customer Centre Report** — the finished dashboard: KPI cards, charts, and slicers

## Data Model

Two tables joined in Power Pivot:

- **Calls** — `Call number`, `Customer ID`, `Duration`, `Representative`, `Date of Call`, `Purchase Amount`, `Satisfaction Rating`, `FY`, `Day of week`, `Duration Bucket`, `Rating rounded`
- **Customers** — `Customer ID`, `Gender`, `Age`, `City`

Relationship: `Calls[Customer ID]` → `Customers[Customer ID]` (many-to-one)

## DAX Measures

```DAX
Call Count = COUNTROWS(Calls)

Distinct Customers = DISTINCTCOUNT(Calls[Customer ID])

Total Amount = SUM(Calls[Purchase Amount])

Total Duration (mins) = SUM(Calls[Duration])

Avg Rating = AVERAGE(Calls[Satisfaction Rating])

5 Star Calls =
    CALCULATE(
        [Call Count],
        Calls[Rating rounded] = 5
    )
```

## How It Was Built

1. Raw Calls and Customers data loaded onto the **Data** sheet
2. Both tables added to the Power Pivot data model and related on `Customer ID`
3. Pivot tables built from the model on the **Pivot Table** sheet, with the DAX measures above added
4. Slicers (Representative, Day of week, FY, and more) connected across all pivots
5. Charts built from the pivots and linked to the same slicers
6. Conditional formatting applied to KPI cards to flag highs/lows at a glance
7. Header visuals are stock images from Excel — placeholders, not real customer photos

## How to Use

1. Open the workbook in Excel
2. Go to the **Customer Centre Report** sheet
3. Use the slicers to filter by rep, day, fiscal year, or category
4. All KPI cards and charts update automatically with your selection

## Requirements

- Microsoft Excel with Power Pivot enabled (Windows; Power Pivot is not available in Excel for Mac)
