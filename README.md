# Call Center Dialer Operations & MIS Dashboard

An Excel dashboard that tracks call volume, answer rate, abandonment and handle time across regions, channels, queues and business units.

![Dashboard](images/Dialer_Operations_&_MIS_IMG.png)

## Problem

Call records sit as thousands of raw rows. A manager cannot quickly see how many calls came in, how many were answered, how many dropped, or where the load is.

## Solution

One Excel file that cleans the data with Power Query, summarises it with PivotTables and shows it on a single dashboard with slicers.

## Data

10,000 records dated 1 January 2021 to 3 December 2026, covering 3 regions, 53 countries, 58 sites, 20 queues and 5 business units. This is a practice dataset, not real company data.

## Key numbers

| Metric | Value |
|---|---|
| Offered calls | 2,805,813 |
| Handled calls | 2,656,676 |
| Abandoned calls | 149,137 |
| Connect rate | 94.68% |
| Abandon rate | 5.32% (flagged "Amber risk" above 5%) |
| Average handle time | 9.00 minutes |

## Findings

- **Region:** EMEA carries 56% of offered calls, APAC 34% and AMER 10%.
- **Channel:** Voice, Email and Chat are close to each other (956K, 930K and 919K offered).
- **Queue:** Support is the largest queue group, with about half of all offered calls.
- **Business unit:** E-commerce has the most offered calls (585K). Retail has the highest abandon rate (5.46%).
- **Hour:** Abandon rate ranges from 4.73% (hour 1) to 5.78% (hour 11).

## How it was built

- **Power Query:** loads the CSV, sets data types, trims and cleans text, shortens weekday and month names, and adds `RecordID`, `Vol_Check` (handled + abandoned = offered) and `Region_Site`.
- **PivotTables:** 14 PivotTables with calculated fields for connect rate, drop rate and average handle time.
- **Dashboard:** 6 KPI cards linked to pivot cells and 6 PivotCharts.
- **Slicers:** Year, Region, Channel, Queue and Tier.

## Limitations

- 2026 has far fewer records than earlier years, so do not compare it with them directly.
- The monthly chart adds all years together. January looks highest mainly because of the extra January 2026 records.
- Some queue names do not match the channel or tier columns (for example, a voice queue marked as Chat). The dashboard uses the columns as given.
- The raw CSV is not included. The data is saved inside the workbook, but **Refresh** will not work without the source file.

## Files

```
├── README.md
├── Call_Center_Operations_MIS_Dashboard.xlsx
└── images/
    └── 01-dashboard.png
```

## Author

**Shayantan Mitra** | MIS and Data Analysis
[LinkedIn](https://www.linkedin.com/in/shayantanmitra96/) | [GitHub](https://github.com/Dairanji)
