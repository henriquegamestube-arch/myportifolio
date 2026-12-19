# Insurance Operations Analytics

A Power BI semantic model for insurance support operations: demand volume, backlog dynamics, aging analysis and SLA tracking over a star schema with a marked date table.

## Model design

- Fact: `fct_support_demands`, one row per demand, with opened and closed dates.
- Dimensions: `dim_date` (marked date table, contiguous), `dim_team`, `dim_status`, `dim_demand_type`, `dim_priority`.
- Measures are organized in display folders: volume and backlog, aging, SLA, and time intelligence.

## Advanced techniques

- **Backlog dynamics:** opened minus closed per period, so managers see whether the queue is growing or draining, not just its size.
- **Aging buckets:** open demands segmented into 0 to 7, 8 to 15, 16 to 30 and 30+ days, computed with row level date differences inside the filter context.
- **Filter context discipline:** every measure is written to behave correctly under slicers for team, type and priority, using CALCULATE with explicit status sets instead of visual level filters.
- **Time intelligence:** month to date, previous month and year over year comparisons anchored on the marked date table.

## Code excerpt

Two core measures, partial view. The full measure library is available on request.

```dax
Demands Open =
CALCULATE (
    [Demands Opened],
    fct_support_demands[status] IN { "Open", "In Progress", "Waiting" }
)

Avg Age Days Open =
AVERAGEX (
    FILTER (
        fct_support_demands,
        fct_support_demands[status] IN { "Open", "In Progress", "Waiting" }
    ),
    DATEDIFF ( fct_support_demands[opened_date], TODAY (), DAY )
)

Demands 8 to 15 Days =
CALCULATE (
    [Demands Open],
    FILTER (
        fct_support_demands,
        VAR Age = DATEDIFF ( fct_support_demands[opened_date], TODAY (), DAY )
        RETURN Age > 7 && Age <= 15
    )
)

// ... SLA attainment, backlog trend and time intelligence measures
// continue in the full implementation
```

## Stack

Power BI · DAX · Power Query · dimensional modeling
