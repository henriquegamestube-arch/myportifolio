# Qlik Sense Sales and Operations App

A Qlik Sense application model for sales and operations KPIs, built as a clean associative model: one fact table, conformed dimensions, a master calendar, and governed mapping tables so labels stay consistent across every sheet.

## Model design

- Fact: `FactOrders` with order grain, derived calendar fields and mapped region labels.
- Dimensions: customer, product and a master calendar generated in script.
- Governance: mapping tables centralize status groups and region names, so a label change happens in one place and propagates everywhere.

## Advanced techniques

- **Governed labels with ApplyMap:** raw status and region codes are translated through mapping tables at load time, with an explicit `Unknown` fallback instead of silent nulls.
- **Master calendar in script:** year, month and period fields are derived once in the load script, keeping set analysis expressions short and consistent.
- **Set analysis KPIs:** current period, previous period and year to date measures are expressed with set identifiers over the master calendar, so selections behave predictably for business users.
- **Associative discipline:** keys are kept single purpose to avoid synthetic keys and circular references in the data model viewer.

## Code excerpt

Mapping tables and the start of the fact load, partial view. The full script and expression library are available on request.

```qlik
// Mapping tables: governed labels in one place

MapStatusGroup:
MAPPING LOAD * INLINE [
    status, status_group
    Open, Open
    In Progress, Open
    Waiting, Open
    Resolved, Closed
    Closed, Closed
];

MapRegionName:
MAPPING LOAD * INLINE [
    region_code, region_name
    N, North
    NE, Northeast
    C, Central
    SE, Southeast
    S, South
];

FactOrders:
LOAD
    order_id,
    customer_id,
    Date(order_date) AS order_date,
    Year(order_date) AS order_year,
    Month(order_date) AS order_month,
    region_code,
    ApplyMap('MapRegionName', region_code, 'Unknown') AS region,
    // ... measures, dimensions and master calendar continue
    // in the full implementation
```

## Stack

Qlik Sense · data modeling · set analysis
